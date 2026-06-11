# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-8to32.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-8to32.s`
Positive byte-source `umop4s` coverage for `za?.s` destinations under `+sme-mop4`, exercising the same source single/list permutations as the `umop4a` byte file. Study note: byte-form and halfword-form files together show the opcode nibble differences that come only from element width and mnemonic family.
