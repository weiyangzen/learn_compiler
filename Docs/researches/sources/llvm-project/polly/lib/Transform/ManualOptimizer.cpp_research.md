# Research: sources/llvm-project/polly/lib/Transform/ManualOptimizer.cpp

## Purpose

`ManualOptimizer.cpp` applies loop transformations requested through LLVM loop metadata or pragmas to Polly schedule trees. It currently recognizes unroll and loop-distribution/fission metadata and checks legality with dependence analysis.

## Important APIs and Data Structures

- `polly::applyManualTransformations(Scop *S, isl::schedule Sched, const Dependences &D, OptimizationRemarkEmitter *ORE)` is the exported entry point.
- `IgnoreDepcheck` allows requested transformations despite failed dependence verification.
- Helpers include `hasUnrollTransformation`, `findFirstDebugLoc`, `findTransformationDebugLoc`, `applyLoopUnroll`, `applyLoopFission`, and `getLoopMDProps`.
- `SearchTransformVisitor` recursively walks schedule tree bands and applies one transformation at a time.

## Control Flow

The public function repeatedly asks `SearchTransformVisitor` to apply one transformation until no more transformation metadata is found. The visitor searches innermost bands first, requires single-member bands with `BandAttr` metadata, scans loop metadata operands in order, and applies the first recognized transformation. Fission is validated with `Dependences::isValidSchedule`; if invalid, the transformation is rolled back unless `polly-pragma-ignore-depcheck` is set, and optimization remarks are emitted when possible.

## Dependencies

The file depends on Polly `ManualOptimizer`, `DependenceInfo`, `ScheduleTreeTransform`, `ScopHelper`, options, debug support, LLVM loop metadata utilities, `LoopInfo`, `OptimizationRemarkEmitter`, and ISL schedule nodes.

## Integration Points

Loop metadata is attached to ISL bands through `BandAttr` created in `ScopHelper.cpp`. This optimizer consumes that metadata after scheduling and before code generation. It uses schedule-tree transformation helpers such as full/partial unroll and max fission, and it emits LLVM optimization remarks for accepted or rejected pragma requests.

## Risks

Only one transformation per pass through the schedule is applied, and if multiple metadata transformations are present on one loop the later ones can be ignored until follow-up metadata exposes them. Dependency verification is required for fission; bypassing it is explicitly unsafe unless the user accepts the risk. Multi-member bands are ignored because metadata is not specific enough to choose a member. Rollback must also remove the failed metadata prefix to avoid retry loops.

## Test and Build Signals

Tests should cover unroll enable/count/full metadata, unroll disable and all-transforms-disable, loop distribution metadata, dependence-violation rollback, `polly-pragma-ignore-depcheck`, optimization remarks, and follow-up metadata ordering. Build signals include compatibility with LLVM loop metadata helper APIs and ISL schedule-node transformations.
