# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-facge-facgt.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-facge-facgt.s`
Purpose: verifies vector absolute FP compare instructions plus alias canonicalization: `facle` must print as reversed-operand `facge`, and `faclt` as reversed-operand `facgt`. Key config is `+neon,+fullfp16`, which is needed because half-precision forms are present; dependencies are assembler parsing and pretty-print normalization. Integration role is alias/regression coverage across `4h/8h/2s/4s/2d`; risk is that only valid encodings are covered, not alias rejection or malformed operand diagnostics. Study note: the repeated CHECK lines intentionally assert canonical disassembly, not preservation of the alias spelling.
