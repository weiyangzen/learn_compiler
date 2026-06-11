# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/valid-xfail.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/valid-xfail.s`
Known-missing positive coverage: paired-single compare instructions and `rorv` should eventually assemble for this mode but currently do not, so the file is marked `XFAIL: *` and expects no `encoding`. It serves as a backlog ledger for unimplemented valid instructions; risk is low granularity because any single newly-supported mnemonic changes the whole file’s status.
