# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v5_invalid.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v5_invalid.s`
Purpose: negative test for DWP unit-header parsing with unsupported DWARF version `7`. Important bits: malformed units still arranged like valid TUs/CU, and checks that only warnings appear while generated indexes are still printed. Dependencies/integration: `llvm-dwp` creates the DWP, `llvm-dwarfdump -manually-generate-unit-index` must warn instead of crashing. Risks/study notes: validates graceful degradation on bad headers.
