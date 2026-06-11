# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/wrong-unit-type-info-v4.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/wrong-unit-type-info-v4.s`
Purpose: negative DWARF4 test for a top-level DIE that is not a compile unit. Important bits: `.debug_info.dwo` starts with abbrev code `1`, and `.debug_abbrev.dwo` maps it to `DW_TAG_string_type`. Dependencies/integration: `llvm-dwp` validates DIE tag semantics after header parsing. Risks/study notes: very small repro for “top level DIE is not a compile unit”.
