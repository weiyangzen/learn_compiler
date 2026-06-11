# Research: sources/llvm-project/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp`
- Purpose: emits or replaces a module-level `__cfi_check` routine for cross-DSO control-flow integrity using type metadata.
- Important symbols/configuration: `CrossDSOCFI::extractNumericTypeId`, `buildCFICheck`, `runOnModule`; module flag gate `"Cross-DSO CFI"`; statistic `NumTypeIds`; branch-weight metadata via `VeryLikelyWeights`.
- Dependencies/integration: scans `MD_type` on `GlobalObject`s plus named metadata `cfi.functions`; creates `__cfi_check` and `__cfi_check_fail`; uses `Intrinsic::type_test` and `Triple` for ARM/thumb attribute adjustment.
- Risks/study notes: only 64-bit numeric type IDs are accepted; anonymous-namespace vtables are filtered out by metadata shape; existing frontend weak stubs are overwritten by `deleteBody()`. The generated switch falls back to trap on unknown IDs or failed `type_test`.
