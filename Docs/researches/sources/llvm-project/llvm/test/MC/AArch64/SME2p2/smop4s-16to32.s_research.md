# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-16to32.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-16to32.s`
- Purpose: positive encoding test for signed integer widening `smop4s` from 16-bit inputs to 32-bit accumulation.
- Key coverage: mirrors the `smop4a` layout matrix but for the `s` opcode variant.
- Integration role: ensures both signed MOP4 opcode flavors are represented for 16->32 widening.
- Risks/study notes: differences from `smop4a-16to32.s` are mostly opcode bits, so paired reading is useful.
