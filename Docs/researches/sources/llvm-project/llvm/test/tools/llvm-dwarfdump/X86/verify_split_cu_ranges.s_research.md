# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_split_cu_ranges.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_split_cu_ranges.s`
Purpose: positive sanity test that a split compile unit containing only `DW_AT_ranges` verifies successfully. The file is intentionally tiny: one `.debug_info.dwo` CU with one abbrev in `.debug_abbrev.dwo`; integration is dwo verification of range-bearing units, and the study note is that it guards against over-eager verifier requirements for extra split-unit context.
