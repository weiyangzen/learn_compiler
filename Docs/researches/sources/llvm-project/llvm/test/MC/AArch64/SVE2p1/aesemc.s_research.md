# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesemc.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesemc.s`
Positive encoding file for `aesemc`. It tests x2 and x4 register-list forms, lane-indexed `q` sources, required features, unknown decoding without support, and encoding round-trip.

Risk/study note: the family of AES tests is repetitive by design; that redundancy is important because each mnemonic has separate opcode-table entries even when the operand grammar is shared.
