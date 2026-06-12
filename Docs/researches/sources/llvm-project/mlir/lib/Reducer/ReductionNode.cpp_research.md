# Research: sources/llvm-project/mlir/lib/Reducer/ReductionNode.cpp

## Purpose
Implements reduction-tree nodes that represent candidate variants during MLIR reduction.

## Important APIs/data structures
`ReductionNode` stores a parent pointer, cloned module, target region, current/start ranges, size, interestingness, variant children, and a bump-pointer allocator. `Range` pairs identify operation index intervals to keep.

## Control Flow
Construction sets the root parent to self and clones the parent module for child nodes. `initialize` clones the module with `IRMapping` and locates the corresponding region. `generateNewVariants` first drops individual ranges, then splits the largest remaining range into halves. `update` records interestingness/size, resets ranges for interesting nodes, and erases modules for uninteresting nodes.

## Dependencies
Depends on `ReductionNode.h`, `IRMapping`, LLVM STL helpers, and `Tester::Interestingness`.

## Integration Points
Consumed by `ReductionTreePass.cpp` traversal logic to enumerate, test, and select reduced module variants.

## Risks
Range splitting depends on operation index stability after rewrites. `llvm_unreachable` is used for clone/region lookup failures, so malformed assumptions become hard crashes.

## Test/build signals
Reducer tests should cover range deletion, range splitting, smallest-interesting selection, and memory release of uninteresting variants.
