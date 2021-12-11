# Motivation

The current calculation system is long overdue for an overhaul. It works well for baked-in sets of formulas but has shortcomings when specification involves more complicated procedures. For example, Ganyu's A1, which increases the Frost Flake CRIT Rate by 20%, requires the Frost Flake calculation to use a new formula with a different CRIT Rate calculation instead of the preexisting one. Using different formulas for similar calculations, such as in this scenario, also prevent optimizers from merging those calculations.

# Design Goal

The goal of the new formula engine includes

- High flexibility when editing the formula, including when the operations may depend on one another,
- Ability to indicate that a portion of the code is reused at multiple places to avoid duplicate computations,
- Fast repeated calculations (comparable to the old one) where each round has slightly different parameters, and
- Ability to add multiple "final formulas" together to form multi-variate optimization.

# Type Structure

This design breaks down formulas into simple blocks such as summation, production, read, etc., allowing for more stringent optimization, terms rearrangement, and potentially automatic finite differentiation. Each *formula* computation either depends on the other formula values (dependencies) or the external values in this system. Thus, the chain of formula dependencies forms a hierarchy that specifies the necessary calculations. This hierarchy consists of nodes, with the root node representing the formula we wish to compute. The type definitions of the node and its relevant objects are as follows.

```
export type Node = ConstantNode | ReadNode | FormulaNode | SubscriptNode | DataNode

interface NodeBase {
  operands: Node[]
}

interface ConstantNode extends NodeBase {
  action: "const"
  value: number

  info?: Info
}
interface SubscriptNode extends NodeBase {
  action: "subscript"
  list: number[]

  info?: Info
}

interface ReadNode extends NodeBase { /* TBD */ }
interface DataNode extends NodeBase { /* TBD */ }

interface FormulaNode extends NodeBase {
  action: Operation
}

type CommutativeMonoidOperation = "min" | "max" | "sum" | "prod"
type Operation = CommutativeMonoidOperation | "res" | "frac" | "threshold_add"

type Info = {
  name?: string
  variant?: "physical" | ElementKey | ReactionModeKey
  unit?: "%" | "flat"
}
```

The `operation` and `operands` fields indicate the type of the node and the values it uses, respectively. Some nodes also have `info` fields, which we will discuss when discussing formula printing in a later section. Finally, we defer the definition of `ReadNode` and `DataNode` until we discuss the mechanics of the formula modification.

## Short Hands

It is unwieldy to use the data structure described earlier. So we also add utility functions returning appropriate nodes. The names of the utility functions generally are the same as the `operation` field of the object. The list follows.

```
function min(...values: (number | Node)[]): FormulaNode
function max(...values: (number | Node)[]): FormulaNode
function sum(...values: (number | Node)[]): FormulaNode
function prod(...values: (number | Node)[]): FormulaNode
function frac(x: number | Node, c: number | Node): FormulaNode {
function threshold_add(value: Node, threshold: number | Node, addition: number | Node): FormulaNode
function subscript(index: Node, list: number[], info?: Info): SubscriptNode
function res(base: number | Node): FormulaNode
```

For example,

```
const out = add(in1, in2, ...)

// same as
const sum = {
  action: "add",
  dependencies: [formula1, formula2, ...]
}
```

Throughout this proposal, we use the shorthands instead of the `Node` object when appropriate.

## Cycles in the Graph

Note that the tree represents the computation in [Static Single Assignment form](https://en.wikipedia.org/wiki/Static_single_assignment_form) (SSA), which is *by design* acyclic. Some formulas may appear to be cyclic when written out in the imperative form:

```
let b = ...
let a = b + c
let b = a + c
```

In such cases, the formula is not written in SSA form, and we can change the variables to turn them into SSA form.

```
let b = ...
let a = b + c
let b2 = a + c
```

# Optimization

There are multiple optimizations one can do to the hierarchy. This section list a few candidates.

## Constant Folding

The values of some nodes don't change across computations. We can directly replace it with fewer computations, such as

- If all operands are `Constant`s, we can apply the operation and replace it with the result (as another `Constant`),

Furthermore, for essentially any model of `ReadNode` and `DataNode`,

- We can always replace `ReadNode` with the node associated with its `key` *if such formula exists*, and
- We can always replace `DataNode` with its only operand (`operands[0]`), after applying all `ReadNode`.

## Flattening

Some operations, such as `add` and `mul`, are [commutative monoid](https://en.wikipedia.org/wiki/Monoid#Commutative_monoid). We can merge nodes with the same commutative monoid operation, e.g. `add(add(1, 2), add(3, 4)) => add(1, 2, 3, 4)`. However, we don't merge nodes **that are used multiple times in the hierarchy**. It is more efficient to keep such nodes separated.

## Deduplicating

Some formulas appear multiple times at different places in the hierarchy. We can replace the duplicated formula with either of the duplicated nodes so they can share the result. These formulas include

- `ReadNode`s with the same `key`,
- Any nodes with the same dependencies in the same order, and
- Any commutative monoid nodes with the same dependencies in any order.

Furthermore, if any two commutative monoid nodes have more than one common dependency, we can separate common nodes into a nested operand.


Note that deduplication may create new opportunities for flattening and vice versa. Thus, we may repeat the two optimizations until we can no longer progress. It is guaranteed to terminate as long as each flattened entry is used only once (and deduplicated entries appear more than once).
