# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/luti4.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti4.s`
This positive suite verifies `luti4` encodings over scalar and grouped destinations with `.b/.h/.s` outputs and `zt0` lookup-table input. Like `luti2.s`, it uses the standard MC round-trip harness and normalized printing, but the lane-space and opcode fields differ. Its integration role is to pin the second lookup-table instruction family separately so parser reuse does not mask encoder or constraint regressions.
