# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/haddw.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/haddw.s`
Purpose: verifies halving/widening add instructions `xvhaddw.*` across signed and unsigned families. Role: protects arithmetic opcodes that combine averaging/halving semantics with widening. Risk/study note: semantics are not executed, so the file’s value is mainly mnemonic-to-encoding coverage.
