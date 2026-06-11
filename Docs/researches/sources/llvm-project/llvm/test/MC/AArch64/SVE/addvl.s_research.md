# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/addvl.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addvl.s`
Positive encoding coverage for `addvl` with `x` and `sp`, using the same boundary immediates as `addpl.s`. Study note: pairing `addpl` and `addvl` makes the opcode distinction visible while keeping operand semantics parallel.
