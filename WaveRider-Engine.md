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
function sum(...values: (number | Node)[]): FormulaNode // `add` Node
function prod(...values: (number | Node)[]): FormulaNode // `mul` Node

function min(...values: (number | Node)[]): FormulaNode
function max(...values: (number | Node)[]): FormulaNode
function frac(x: number | Node, c: number | Node): FormulaNode {
function threshold_add(value: Node, threshold: number | Node, addition: number | Node): FormulaNode
function subscript(index: Node, list: number[], info?: Info): SubscriptNode
function res(base: number | Node): FormulaNode
```

For example,

```
const in1 = prod(a, b, ...)
const out = add(in1, in2, ...)

// same as
const sum = {
  action: "add",
  dependencies: [in1, in2, ...]
}
```

In some scenarios, it is also useful to express the hierarchy as a tree with the operation as the name of each node. The above `out` node would be equivalently expressed with

```
- add // out
 - mul // in1
  - a
  - b
  - ...
 - in2
 - ...
```

Throughout this proposal, we use either form of the shorthands as appropriate.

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

# Formula Modification

Note that the set of nodes described above is sufficient to specify any computations of rational numbers. However, it cannot be used to define functions that compute a specific calculation (e.g., average dmg) from some inputs (e.g. artifact stats). For example, the node `sum(1, prod(2, 3))` computes `1 + 2 * 3` but nothing else.

## `ReadNode`

To specify the input to the calculation, we use `ReadNode` as a placeholder, which will be replaced with appropriate nodes later on. The reason for this design is two-folded. On one hand, we can use `ReadNode` as a function *input* and replace those nodes with appropriate `ConstantNode` when computing the final values. On the other hand, we can also use `ReadNode` to describe any modification that changes the base calculation such as increasing the crit rate, which is par for the course for the Genshin Impact where essentially every character modifies his/her stats or damage outputs in some way.

## `DataNode`

The `ReadNode`s only describes the *read* half of the story; there is also the *write* half where we replace `ReadNode`s with appropriate nodes. There are a few potential designs for the modifications. There are also a few requirements that the design must meet. The design MUST support

- multiple modifications to the same node; the modifications may come from different sources such as character constellation/ascension bonus, artifact set effects, etc., some of which may apply to the same node.
- localized modifications; in formulas such as team buffs, only part of the hierarchy relevant to that character's buff would receive the modification as different members of the team have distinct bonus effects.
- cascading modification; some modifications depend on other nodes, which may be further modified. The design must be able to identify and apply said (further) modification, potentially resulting in yet another layer of modification.
- pre-modified formulas; common formulas such as total ATK can be written a priori, and the system would add modifications later.

We now discuss the two potential designs of `DataNode`. In every design, the `key` of the `ReadNode` is of type `string[]`. Furthermore, there is a `Data` type for mapping the `ReadNode.key` to formulas. The type definition of `Data` is as follows.

```
interface Data {
  formulas: FormulaData
}
interface FormulaData {
  operation?: never
  [key: string]: FormulaContext | Node
}
```

In this definition, each `Data` contains a `FormulaData`, which is a recursive object. The `key` of the `ReadNode` specifies the path from the root of the `FormulaData` to the appropriate formula. An example of `FormulaData` and its associated key-value mapping follows.

```
const data: Data = {
  formula: {
    total: {
      enerRech_: sum(char.enerRech_, weapon.enerRech_, artifact.enerRech_),
      critRate_: sum(char.critRate_, weapon.critRate_, artifact.critRate_),
    },
    base: {
      atk: sum(char.atk, weapon.atk),
    },
  }
}

Mapping

["total", "enerRech_"] => sum(char.enerRech_, weapon.enerRech_, artifact.enerRech_)
["total", "critRate_"] => sum(char.critRate_, weapon.critRate_, artifact.critRate_)
["base", "atk"]        => sum(char.atk, weapon.atk)
```

Each `DataNode` contains the `Data` object for the `ReadNode` to read from.

## Alternative Considered

### Fully Replaceable Nodes instead of `ReadNode`

Instead of designating some nodes as `ReadNode`, every node in this design in the hierarchy has a unique identifier, and the modification can be applied to any node with the given identifier(s). The problem with this design is that the identifiers can hardly be *unique* as different parts of the formula tend to share the same default/unmodified formulas (e.g. base ATK formula) but are applied with different modifications (e.g. different moves in the combo). Even when one always makes a copy when using the default formulas, it is still a challenge to properly identify the correct formula in the correct region in the hierarchy.

### Use `string` instead `string[]` for Keys

Technically, one can use the `string` for the keys instead of `string[]`. This would simplify the lookup process. However, using `string[]` allows us to modify the keys in a much more intuitive manner. For example, for the current character's total ATK, we can use `["total", "atk"]` for the key, and use `["mona", "total", "atk"]` when referring to specific character's total ATK with minimal changes to the `Data` object. This feature of `string[]` keys play a crucial role in designing a structure for team buff, which requires accessing data from multiple `Data` sources.