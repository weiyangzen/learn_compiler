# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-frsqrt-frecp.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-frsqrt-frecp.s`
Purpose: validates vector reciprocal-step instructions `frsqrts` and `frecps` across half/single/double arrangements. Key config is `+neon,+fullfp16` because the half-precision forms are present; dependency is straight assembler encoding rather than disassembler or diagnostics. Integration role is baseline NEON FP arithmetic coverage; risk is no aliasing, round-trip, or feature-negative checks. Study note: this file is useful for comparing the same mnemonic across `.4h/.8h/.2s/.4s/.2d` encodings.
