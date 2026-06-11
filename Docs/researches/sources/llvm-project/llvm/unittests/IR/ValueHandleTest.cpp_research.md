# Research: sources/llvm-project/llvm/unittests/IR/ValueHandleTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/IR/ValueHandleTest.cpp`
- Purpose: behavioral tests for LLVM value handle classes: `WeakVH`, `WeakTrackingVH`, `AssertingVH`, `CallbackVH`, `PoisoningVH`, and debug-only `TrackingVH`.
- Important symbols/configuration: the fixture builds a constant and a transient `BitCastInst`; tests cover equality/ordering semantics, RAUW following vs non-following behavior, nulling on deletion, move operations, `DenseMap` usability, and death tests under `NDEBUG` / `LLVM_ENABLE_ABI_BREAKING_CHECKS`.
- Dependencies/integration/risk/study notes: depends on `ValueHandle.h` callback ordering and RAUW/deletion machinery. The most integration-heavy checks are callback reentrancy (`DestroyingOtherVHOnSameValueDoesntBreakIteration`, `AssertingVHCheckedLast`) and recovery during deletion; these protect iterator stability and destruction order, so regressions here are subtle and high impact.
