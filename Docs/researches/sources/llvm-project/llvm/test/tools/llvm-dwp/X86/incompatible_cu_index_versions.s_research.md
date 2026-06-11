# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/incompatible_cu_index_versions.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/incompatible_cu_index_versions.s`
Purpose: negative test for mixed CU index version handling. Important bits: a v5 split compile unit alongside a prebuilt `.debug_cu_index` header declaring version `2`, expecting `llvm-dwp` to reject the mismatch. Dependencies/integration: directly exercises DWP reader compatibility checks, not index generation. Risks/study notes: minimal manual index layout is enough to reach the version gate.
