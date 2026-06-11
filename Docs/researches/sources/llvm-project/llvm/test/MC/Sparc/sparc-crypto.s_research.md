# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-crypto.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-crypto.s`
Purpose: feature-gated SPARC crypto ISA coverage under `+crypto`. It includes AES round/key expansion ops, Camellia, CRC32C, DES, hash opcodes (`md5/sha*`), and Montgomery helpers (`mpmul/montmul/montsqr`); risk is breadth, since many opcodes differ only in low sub-op fields or small immediates.
