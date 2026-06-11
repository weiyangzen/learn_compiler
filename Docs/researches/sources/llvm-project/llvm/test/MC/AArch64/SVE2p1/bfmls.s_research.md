# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmls.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmls.s`
Positive encoding test for `bfmls`, covering both lane and predicated-vector forms, legal `movprfx`, feature gating, unknown decoding, and round-trip disassembly.

Study note: compare to `bfmla.s`; operand grammar is shared while arithmetic opcode fields change. Integration role: exact-byte MC contract.
