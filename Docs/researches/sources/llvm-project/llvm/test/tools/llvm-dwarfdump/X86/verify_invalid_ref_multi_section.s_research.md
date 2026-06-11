# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ref_multi_section.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ref_multi_section.s`
Purpose: regression that verifier does not misapply `.debug_types` local offsets when checking `.debug_info` references. It constructs a full type unit in `.debug_types` plus a compile unit in `.debug_info` referencing a declaration DIE via `DW_AT_signature`; integration is multi-section reference handling for debug types, and the risk is accidental cross-section offset interpretation producing false errors.
