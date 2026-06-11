# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/add-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/add-diagnostics.s`
Negative SME2 test for ZA-tile `add` forms. It validates index-offset range `[0,7]`, selector register range `w8-w11`, matrix operand suffix expectations (notably `.d` in the checked forms), vector grouping requirements (`vgx2` vs `vgx4`), strict consecutive/aligned vector-list rules, and tied-operand equality for register-list destination forms. Integration role is complex operand-shape coverage for SME2 tile arithmetic; it is the densest parser test in this subset and a likely hotspot for breakage when operand grammar or diagnostics are refactored.
