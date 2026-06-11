# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/incompatible_tu_index_version.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/incompatible_tu_index_version.s`
Purpose: negative test for incompatible TU index versioning against a v2 CU index. Important bits: valid-enough v4 CU, dummy `.debug_types.dwo`, `.debug_cu_index` version `2`, and `.debug_tu_index` version `5`. Dependencies/integration: proves `llvm-dwp` cross-validates CU and TU index versions in a DWP input. Risks/study notes: type-unit payload is intentionally minimal because only header compatibility matters.
