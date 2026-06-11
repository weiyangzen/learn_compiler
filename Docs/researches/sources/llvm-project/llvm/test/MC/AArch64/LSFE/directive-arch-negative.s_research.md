# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch-negative.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch-negative.s`
Negative directive test proving `.arch armv9.6-a+nolsfe` disables LSFE even after it was enabled earlier in the same file. The single instruction `ldfadd h0, h1, [x2]` acts as the feature probe. Integration role is extension toggling in the assembler state machine; risk is leakage of prior feature state across directives.
