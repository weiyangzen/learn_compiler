# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-64.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-64.s`
Positive 64-bit destination coverage for `usmop4s`, explicitly depending on `+sme-mop4,+sme-i16i64` and validating unknown disassembly without `sme-mop4`. It isolates the `.d` opcode family while reusing the same operand topology as the 32-bit file.
