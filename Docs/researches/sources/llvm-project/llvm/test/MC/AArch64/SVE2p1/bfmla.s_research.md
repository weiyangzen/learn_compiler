# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmla.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmla.s`
Positive encoding coverage for `bfmla` in lane form (`z?.h[imm]`) and predicated vector form, with legal `movprfx` sequences. Requires `+sve-b16b16`; tests both `+sve2` and `+sme2`.

Integration role: locks opcode bytes for two operand encodings under one mnemonic. Study note: the file is a compact map of BF16 fused-multiply forms available in MC.
