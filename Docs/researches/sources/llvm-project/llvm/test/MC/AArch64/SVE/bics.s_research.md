# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bics.s`
Positive encoding coverage for `bics p?.b, p?/z, ...`, using two representative cases. Its main role is fixing opcode bytes and confirming the mnemonic does not alias away like `ands`/`movs` did in the earlier family.
