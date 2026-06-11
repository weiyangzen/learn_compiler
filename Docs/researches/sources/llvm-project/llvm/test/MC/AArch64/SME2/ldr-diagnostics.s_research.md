# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ldr-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldr-diagnostics.s`
This tiny diagnostics file enforces that the SME2 lookup-table load mnemonic only accepts `zt0`, not arbitrary `ztN`. It is narrowly scoped but important because it pins a semantic restriction that cannot be inferred from generic register-class parsing alone. The exact diagnostic text is part of the contract here.
