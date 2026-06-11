# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/invalid.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/invalid.s`
Purpose: intentionally corrupted Mach-O+DWARF assembly fixture. Important content: comments state `DW_AT_low_pc` was modified to exceed `DW_AT_high_pc`; the file includes full text, line tables, Apple accelerator tables, and debug info for `g` and `main`. Integration: used to verify dsymutil’s handling of invalid ranges and malformed DWARF metadata. Risks/study notes: one of the most ABI/tooling-relevant fixtures here; small changes to raw encodings would defeat the regression.
