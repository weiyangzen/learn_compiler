# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips2.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips2.s`
Negative feature-matrix test for `mips64r6`, rejecting MIPS II-era branch-likely, HI/LO, multiply, and trap-immediate forms. The `RUN` line switches both triple and CPU to `mips64r6`, so this file validates 64-bit r6 gating rather than plain 32-bit parsing. Important note: comments again carve out `div/divu` because the r6 encoding story is special and covered in valid tests.
