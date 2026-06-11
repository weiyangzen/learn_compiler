# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/multiple_debug_info_sections_in_dwp.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/multiple_debug_info_sections_in_dwp.s`
Purpose: negative DWP-reader test for multiple `.debug_info.dwo` sections via COMDAT groups. Important bits: one complete unit-bearing group, one empty extra group, and a stub `.debug_cu_index`; expected error is “exactly one occurrence”. Dependencies/integration: ensures input normalization rejects ambiguous DWP layouts. Risks/study notes: COMDAT use is purely to force duplicate section names.
