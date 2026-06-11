# Research: sources/llvm-project/llvm/test/MC/X86/apx/amx-tile-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/amx-tile-att.s`
- Purpose: AT&T encoding coverage for APX-enabled AMX tile memory/config instructions.
- Important details: tests `ldtilecfg`, `sttilecfg`, `tileloadd`, `tileloaddt1`, `tilestored`; each has a legacy `{evex}` base-register case and an APX extended-register case using `%r28/%r29` and `%tmm6`; negative i386 run expects `ERROR-COUNT-10`.
- Integration/risk/study notes: this exercises EVEX/APX addressing expansion for AMX instructions, not tile arithmetic; the high-value edge is extended GPR use in memory operands for instructions that historically only needed standard registers.
