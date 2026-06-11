# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-16to32.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-16to32.s`
Positive MC test for `umop4s` halfword-to-`za?.s` forms under `+sme-mop4`; structurally it mirrors `umop4a-16to32.s` but with the signed variant’s opcode bits. The file’s value is comparative: only a few encoded bytes change, so failures localize mnemonic/opcode selection rather than operand packing.
