# Research: sources/mold/test/gdb-index-rnglistx.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-rnglistx.sh`
Purpose: regression for DWARF5 `DW_FORM_rnglistx` handling when building `.gdb_index`. Important symbols/config: C++ exception code compiled by Clang with `-gdwarf-5 -ggnu-pubnames`; address table extracted from `.gdb_index` must sort monotonically. Dependencies/integration: native-arch/clang-only targeted bug repro. Risks/study notes: comments clearly explain the child-DIE range leakage bug this prevents.
