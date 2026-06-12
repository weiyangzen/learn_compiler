# Research: sources/llvm-project/mlir/include/mlir/Reducer/ReductionNode.h

## Purpose
This header declares `ReductionNode`, the vertex type used by mlir-reduce to represent variants in a dynamic reduction tree.

## Important APIs/Data Structures
`TraversalMode` enumerates `SinglePath`, `Backtrack`, and `MultiPath`. `ReductionNode::Range` is a pair of operation index bounds. Each node stores a copied `ModuleOp`, target `Region`, parent pointer, size, tester interestingness, current ranges, start ranges, generated child variants, and a bump allocator. It also declares a dynamic BFS-style iterator template with a `SinglePath` specialization.

## Control Flow
A node is initialized by cloning the parent module and locating the corresponding region. `generateNewVariants` splits ranges into child nodes. `update` records tester result and size after a variant is evaluated. Iteration pops nodes from a queue and asks traversal-specific `getNeighbors` logic when to expand variants.

## Dependencies
It depends on `OwningOpRef`, `Tester`, `ModuleOp`, `Region`, `ArrayRef`, LLVM bump allocation, and tool output support.

## Integration Points
`ReductionTreePass` uses nodes to explore reduced IR variants. Reduction patterns operate on the node module region, while `Tester` determines whether a node preserves interesting behavior.

## Risks
The copied module and located region must stay consistent after cloning. Range indices can become stale after rewrite patterns change operation counts. Traversal expansion is dynamic, so iterator invariants depend on `generateNewVariants` and interestingness updates.

## Test/Build Signals
Tests should cover range splitting, node initialization from a module and nested region, interestingness update, module size recording, and traversal behavior for at least single-path reduction.
