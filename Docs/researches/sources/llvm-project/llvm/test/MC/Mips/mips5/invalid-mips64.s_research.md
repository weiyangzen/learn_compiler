# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64.s`
Negative coverage for instructions later than plain MIPS5 when assembling for `mips5`, including `clo/clz`, `dclo/dclz`, `deret`, `jr.hb/jalr.hb`, `madd/msub`, and `mul`; it also checks selector-zero diagnostics. This is the version boundary between MIPS5 and later MIPS32r2/MIPS64r2-style additions. Risk is similar to the MIPS4 files: mixed historical layers in one list.
