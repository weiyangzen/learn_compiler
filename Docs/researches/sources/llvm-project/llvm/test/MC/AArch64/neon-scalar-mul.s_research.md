# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-mul.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-mul.s`
Purpose: scalar multiply-family coverage for `sqdmulh`, `sqrdmulh`, `fmulx`, `sqdmlal`, `sqdmlsl`, and `sqdmull`. Important config is `+neon,+fullfp16` because FP16 `fmulx` is included; dependencies span saturating integer and FP extended multiply spaces. Integration role is a compact scalar analogue of several larger vector/by-element multiply test files; risk is that plain scalar `fmul/fmla` live elsewhere, so mnemonic-family coverage is distributed. Study note: this file is useful for seeing widening long operations and high-half operations side by side.
