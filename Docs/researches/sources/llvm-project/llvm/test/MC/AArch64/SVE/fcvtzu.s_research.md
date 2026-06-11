# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzu.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzu.s`
- Positive test for `fcvtzu` encodings, disassembly, feature gating, and unknown decode behavior.
- Important symbols are the legal destination/source width pairs and the shared `CHECK-*` prefixes; `movprfx` sequences are reused to ensure prefix legality.
- Study note: this file plus `fcvtzs.s` define the expected opcode split between signed and unsigned zero-rounding conversions.
