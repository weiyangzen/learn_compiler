# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-simd-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-simd-shift.s`
Purpose: exhaustive vector immediate-shift matrix covering right shifts, accumulates, rounding variants, insert variants, saturating left/right/narrowing families, and fixed-point FP conversion immediates (`scvtf/ucvtf/fcvtzs/fcvtzu`). Important config is `+neon,+fullfp16`; symbols include low/high-half narrowing forms (`...2`) and both signed/unsigned saturating conversions. Integration role is one of the central MC regression files for AdvSIMD immediate shift encodings, because many mnemonics differ only by a few opcode bits and immediate interpretation. Risk is complexity: broad family coverage but only sparse immediate sampling. Study note: this file is the main local reference for the full NEON immediate-shift naming lattice.
