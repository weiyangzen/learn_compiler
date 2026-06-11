# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-mla-mls-instructions.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-mla-mls-instructions.s`
Purpose: checks integer `mla/mls` and FP `fmla/fmls` vector forms. Important configuration is `+neon,+fullfp16` because half-precision FP accumulate/subtract cases are included; dependencies are encoding matching across integer and FP arrangement classes. Integration role is regression coverage for multiply-accumulate opcode families that are easy to confuse with multiply-only or scalar-by-element variants; risk is that indexed and scalar forms live elsewhere, so this file is not complete coverage of the mnemonic family. Study note: compare `mla/mls` vs `fmla/fmls` to see the different encoding regions for integer and FP NEON.
