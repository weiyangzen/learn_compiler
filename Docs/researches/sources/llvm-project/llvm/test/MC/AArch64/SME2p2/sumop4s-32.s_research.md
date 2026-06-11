# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-32.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-32.s`
- Purpose: positive encoding test for unsigned integer widening `sumop4s` from byte inputs to 32-bit accumulation.
- Key coverage: all four operand-layout forms, exact bytes, feature gating, objdump round-trip.
- Integration role: unsigned MOP4S byte-source coverage.
- Risks/study notes: compare with `sumop4a-32.s` for the opcode delta between `a` and `s`.
