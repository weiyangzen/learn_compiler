# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-cpu-negative.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-cpu-negative.s`
Negative `.cpu` test proving `generic+sve2+nosve` leaves SVE and SVE2 instructions unavailable. It is the CPU-string analogue of the `.arch`/`.arch_extension` negative tests and guards consistent feature implication across configuration entry points.
