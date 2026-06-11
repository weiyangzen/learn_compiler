# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/luti2.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti2.s`
This positive matrix covers `luti2` for scalar and grouped destinations across `.b`, `.h`, and `.s`, using `zt0` plus indexed source lanes. It explicitly demonstrates the legal 1-register, 2-register, and 4-register destination forms and the canonical list printing used by disassembly. The file is valuable as a compact map of how lane width and destination grouping influence encoding fields in the lookup-table instruction family.
