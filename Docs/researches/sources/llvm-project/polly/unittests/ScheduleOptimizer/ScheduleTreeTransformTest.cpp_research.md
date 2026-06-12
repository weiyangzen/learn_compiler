# Research: sources/llvm-project/polly/unittests/ScheduleOptimizer/ScheduleTreeTransformTest.cpp

## Purpose

`ScheduleTreeTransformTest.cpp` verifies Polly schedule-tree transformation logic for identifying full tile prefixes in pre-vectorized schedules.

## Important APIs and Data Structures

The central API is `polly::getPartialTilePrefixes(isl::set ScheduleRange, int VectorWidth)`. The test uses `isl_ctx`, `isl::map`, and `isl::set` to model strip-mined schedules whose range dimensions represent tile prefix and intra-tile lane.

## Control Flow

The test allocates one ISL context, builds three schedules as ISL maps, takes their ranges, calls `getPartialTilePrefixes(..., 2)`, and asserts that the result set equals the expected prefix set. Cases cover a 3-iteration loop starting at 0, a 3-iteration loop starting at 1, and a 6-iteration loop starting at 1.

## Dependencies

It depends on `polly/ScheduleTreeTransform.h`, ISL C++ bindings, raw `isl/ctx.h`, and GoogleTest.

## Integration Points

The test anchors optimizer behavior used when Polly needs to separate full vector tiles from partial boundary tiles.

## Risks

The test focuses on factor 2 and simple one-dimensional strip-mining. Changes in ISL simplification or schedule encoding may require equivalent but differently printed expectations.

## Test and Build Signals

Successful build of `ScheduleOptimizerTests` and passing `ScheduleTreeTransform.getPartialTilePrefixes` indicate the helper recognizes full prefixes for shifted and non-shifted iteration domains.
