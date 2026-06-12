# Research: sources/llvm-project/polly/include/polly/ScheduleTreeTransform.h

## Purpose

`ScheduleTreeTransform.h` declares generic helpers for visiting and rewriting ISL schedule trees plus concrete schedule transformations such as unrolling, fission, tiling, isolate options, and greedy fusion.

## Important APIs and Data Structures

- `ScheduleTreeVisitor<Derived, RetTy, Args...>` is a CRTP visitor that dispatches by ISL schedule-node type.
- `RecursiveScheduleTreeVisitor` adds recursive traversal and a schedule-root overload.
- `ScheduleNodeRewriter` recursively visits while allowing node updates, with a warning that structural replacement can confuse traversal.
- Utility functions include `isBandMark`, `getBandAttr`, `hoistExtensionNodes`, `applyFullUnroll`, `applyPartialUnroll`, `applyMaxFission`, `getPartialTilePrefixes`, `getIsolateOptions`, `getDimOptions`, `tileNode`, `applyRegisterTiling`, and `applyGreedyFusion`.

## Control Flow

Visitors dispatch on node type (`domain`, `band`, `sequence`, `set`, `leaf`, `mark`, `extension`, `filter`) and then call derived handlers. Recursive visitors descend children by default. Transform functions accept schedule nodes or schedules, construct ISL options or new tree structure, and return updated schedules/nodes.

## Dependencies

The header depends on `polly/Support/ISLTools.h`, LLVM `ArrayRef`, LLVM error handling, assertions, and ISL C++ no-exception wrappers.

## Integration Points

Schedule optimization, manual transformations, matmul optimization, and AST-generation preparation can use these helpers. `BandAttr` connects schedule mark nodes with metadata about transformed bands.

## Risks

Schedule-tree rewrites can invalidate traversal positions, especially when the node hierarchy changes during `ScheduleNodeRewriter`. Functions such as full unroll require constant iteration counts. Greedy fusion must preserve validity constraints from dependences. Extension-node hoisting assumes added domains do not overlap.

## Test and Build Signals

Tests should cover each node type in visitors, no-op and transformed traversals, invalid structural rewrites, unroll/fission/tile examples, and fusion under dependence constraints. Build signals include ISL enum or schedule-node API changes.
