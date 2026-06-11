# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalb.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalb.s`
Assembler/disassembler regression for legal `smlalb` encodings, using `CHECK-INST`, `CHECK-ENCODING`, feature gating (`CHECK-ERROR`), and unknown decoding with `llvm-objdump --mattr=-sve2`. It covers vector and indexed forms plus legal `movprfx` adjacency, so it validates parser, encoder, object emission, and pretty-printer behavior; main risk is byte-level brittleness if opcode layouts or mnemonic formatting change.
