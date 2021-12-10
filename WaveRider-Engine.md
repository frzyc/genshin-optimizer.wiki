# Motivation

The current calculation system is long overdue for an overhaul. It works well for baked-in sets of formulas but has shortcomings when specification involves more complicated procedures. For example, Ganyu's A1, which increases the Frost Flake CRIT Rate by 20%, requires the Frost Flake calculation to use a new formula with a different CRIT Rate calculation instead of the preexisting one. Using different formulas for similar calculations, such as in this scenario, also prevent optimizers from merging those calculations.

# Design Goal

The goal of the new formula engine includes

- High flexibility when editing the formula, including when the operations may depend on one another,
- Fast repeated calculations (comparable to the old one) where each round has slightly different parameters, and
- Ability to add multiple "final formulas" together to form multi-variate optimization.

# Detailed Design

We now discuss the design of the new formula engine.

## Storage Structure

The new formula engine breaks down formulas into the simplest building blocks, such as summation, production, read, and write. This allows for more stringent optimization, terms rearrangement, and potentially auto-differentiation.

In this system, each *formula* calculates its result either from the results of other formulas (dependencies) or the external values. Thus, the chain of formula dependencies forms a hierarchy that specifies the necessary calculations. Its structure is as follows.

```
type Formula = {
  action: "add" | "mul" | ...
  dependencies: Formula[]
} | ReadFormula | number

type ReadFormula = {
  action: "read"
  dependencies: Formula[] // Always empty
  id: string[]
}
type WriteFormula ={
  action: "write"
  dependencies: Formula[] // Has 1 entry
  context: Context
}
type Context {
  [key: string]: Context | Formula
}
```

The `action` field indicates the type of calculation, and `dependencies` indicate the values used. Some formulas may already be calculated; they will be simple numbers. In addition, there are two unique formulas, `ReadFormula` and `WriteFormula`, both of which are relevant to the concept of *context*, which we will now discuss.

## Context

It is common to override the calculation for only a specific portion of a formula, such as EoSF4, which increases burst damage based on the character's energy recharge. Formulas in the same part of the hierarchy must use the same calculation for named formulas such as total HP or CRIT Rate. So we assign a *context* to a hierarchy using `WriteFormula`. The context in `WriteFormula` applies to the entry in its `dependencies` and all formulas in that hierarchy. At the other end, `ReadFormula` is used to retrieve results for an `id` from the current context. This means that formulas with the same context will use the same value for the `["total", "hp"]` calculation. The `ReadFormula` retrieves the formula only after all *editings* are performed. So it can be seen as a kind of late-binding that follows applied modifications.

The `id` is a path from the context to the result. As an example, given a context

```
const context = {
  a: {
    b: 3
  }
}
```

the value at `id ["a", "b"]` is 3.

After the formula is created (and appropriately edited), it is `optimized` into an opaque read-only form, which may not be serialization. So this process must be done after the worker boundary. The optimization mainly focuses on reducing unnecessary work and optimizing for repeated application of the formula

## Optimization

There are multiple optimizations one can do to the formula. This section list a few candidates.

### Constant Folding

The values of some formulas don't change across computations. We can directly replace it with fewer computations, such as

- If all formula dependencies are a constant (`number`), we can apply the formula and replace it with the result,
- If the index of the array subscript formula (`pick`) is a constant, we can apply the formula and replace it with the result,
- We can always replace `ReadFormula` with the formula associated with its `id`, *if exist*, and
- We can always replace `WriteFormula` with its dependencies (after applying `ReadFormula`).

Note that some `ReadFormula` may not have associated value in its Context. In such cases, we treat them as inputs and don't constant-fold.

### Merging Formulas

Some formulas are mathematical groups, such as summation. We can merge nesting group formulas, e.g. `(1 + 2) + (3 + 4) => (1 + 2 + 3 + 4)`. However, we don't merge nested formulas **that are used multiple times in the hierarchy**. It is cheaper to keep the nested formula if they are used at least twice.

### Deduplicating Formulas

Some formulas appear multiple times at different places in the hierarchy. We can replace duplicated versions with a single, unified formula so that they can share the result. The formulas include

- ReadFormula with the same `id`,
- Any formulas with the same dependencies in the same order, and
- Any group formulas with the same dependencies in any order.

Furthermore, if any two group formulas have more than one common dependency, we can separate common entries into a nested formula.


Note that deduplication may create new opportunities for merging and vice versa. Thus, we may repeat the two optimizations until no further progress is made. As long as each nested merged entry is used only once, and each deduplicated entry has two or more dependencies, it is guaranteed to terminate.

## Short Hands

It is unwieldy to use the data structure described in the earlier chapter. So we also add utility functions that return appropriate formula objects such as

```
const sum = add(formula1, formula2, ...)

// same as
const sum = {
  action: "add",
  dependencies: [formula1, formula2, ...]
}
```

For contextual functions, we use the type system to make sure that all `ReadFormula` ids are set appropriately. To use contextual formulas, one must first create a context object

```
const context = {
  a: {
    b: formula1
  }
}
```

Then pass it through the `readContext` utility function to create a list of `ReadFormula` with the same structure as the original context.

```
const read = readContext(context, pathPrefix)

// same as
const read = {
  a: {
    b: {
      action: "read",
      dependencies: [],
      id: ['a', 'b'],
    },
  },
}
```

### Example

For an example of the usage of the new formula system, consider a simplified formula that calculates the total ATK. We first list all formulas and inputs in the context.

```
const input = readContext({
  art: { atk: todo },
  char: { atk: todo },
  weapon: { atk: todo },
})

const baseFormula = {
  atk: add(input.char.atk, input.weapon.atk)
}
const base = readContext(baseFormula, ['base'])

const totalFormula = {
  atk: add(base.atk, input.art.atk),
}
const total = readContext(totalFormula, ['total'])

const dmgFormula = {
  dmg: mul(total.atk, ...)
}

const context = {
  base: baseFormula, total: totalFormula
}
const read = {
  base, total, ...input
}
```

At this point, `context` is a template for the basic formula that one can use, and `read` is a list of formulas that one can lazy load. We then make a copy of `context` to make an edit. For example, suppose that we have a modifier that increases `base.atk` by 10, then the code would be as follows.


```
const c = deepClone(context)
const eager = c.base.atk, late = read.base.atk
c.base.atk = add(10, c.base.atk)
```

In this case, all formulas that use `base.atk`, such as `c.total.atk`, will see that `base.atk` has been increased by 10.

Note that `eager` is an eager binding that binds to the formula when it is read and so will have the formula `char.atk + weapon.atk`. OTOH, `late` is a late binding and will include all modifications to the `context[id]` afterward. That is, it'll have the formula `10 + (char.atk + weapon.atk)`.