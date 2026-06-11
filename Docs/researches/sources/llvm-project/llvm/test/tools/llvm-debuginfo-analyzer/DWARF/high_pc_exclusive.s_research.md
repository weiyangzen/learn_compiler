# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/DWARF/high_pc_exclusive.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/DWARF/high_pc_exclusive.s`
- Purpose/role: Regression that addresses exactly at `DW_AT_high_pc` are excluded from the child scope.
- Key content: i686 assembly for a loop in `main`; a lexical block uses `DW_AT_low_pc` + `DW_AT_high_pc`, and FileCheck ensures line mapping at `0x3c` belongs only to the parent scope.
- Risks/study notes: Compact scope-boundary specimen for exclusive-end semantics in analyzer output.
