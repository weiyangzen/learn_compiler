# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/LoopExtension/LoopExtensionOps.td

## Purpose
Declares the Transform dialect loop extension operation for hoisting loop-invariant subset operations.

## Important APIs/data structures
Defines `transform.loop.hoist_loop_invariant_subsets` as `HoistLoopInvariantSubsetsOp`. It implements `TransformOpInterface`, `TransformEachOpTrait`, `MemoryEffectsOpInterface`, and `ReportTrackingListenerFailuresOpTrait`. It takes a single transform handle and has no results.

## Control flow
At interpretation time the transform applies `applyToOne` to each payload loop-like op. It finds matching subset extraction/insertion pairs, introduces loop-carried values, and hoists safe invariant subsets from the targeted loop. For loop nests, callers must apply it from inner to outer loops.

## Dependencies
Includes Transform dialect and interfaces plus side-effect interfaces. The C++ declaration references `LoopLikeOpInterface` through the generated header.

## Integration points
Integrates with Transform interpreter iteration through `TransformEachOpTrait` and with the tracking listener so replacement loop-like ops update handles.

## Risks
Overlapping or conflicting subset ops prevent safe hoisting. Since loop-like ops can be replaced, tracking listener behavior is critical to preserve handle validity.

## Test/build signals
Tests should cover successful hoisting, conflict rejection, nested loop ordering, parser/printer behavior, and handle tracking after loop replacement.
