# Research: sources/llvm-project/llvm/unittests/Frontend/HLSLBindingTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/Frontend/HLSLBindingTest.cpp`
- Purpose: tests HLSL resource binding bookkeeping, overlap detection, free-range computation, duplicate suppression, and allocation of new bindings.
- Important symbols: `hlsl::BindingInfoBuilder`, `hlsl::BindingInfo`, `BindingSpaces`, `RegisterSpace`, `findAvailableBinding`; matcher `HasSpecificValue`; helper `checkExpectedSpaceAndFreeRanges`.
- Dependencies: `HLSLBinding.h`, `DXILABI.h`, `ArrayRef`, `gmock`, `gtest`; uses DXIL `ResourceClass` values (`SRV`, `UAV`, `CBuffer`, `Sampler`).
- Integration role: validates ABI-relevant register/space layout logic for HLSL resource assignment, including unbounded arrays and `uint32_t` boundary behavior.
- Risks: tests focus on range arithmetic and free-space shape, so internal representation changes may require coordinated updates; exact overlap handling depends on caller-supplied `Cookie`, which is subtle and explicitly tested.
- Study notes: `TestFindAvailable` shows the intended allocation policy most clearly; `TestExactOverlap` and `TestNoOverlapWithDuplicates` explain why `Cookie` exists.
