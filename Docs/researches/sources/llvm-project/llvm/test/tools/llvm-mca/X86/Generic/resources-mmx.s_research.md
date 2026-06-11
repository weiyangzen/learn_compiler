# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-mmx.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-mmx.s`
Purpose: broad MMX scheduler regression spanning moves, packs, adds/subs, compares, multiplies, shifts, unpacks, bitwise ops, and `emms`. Important symbols split into clear classes: `emms` is very expensive and side-effecting (`31 uOps / 31 cyc / 10.33 RT`), simple logic is cheap (`pand`/`por`/`pxor` at `1 uOp / 1 cyc / 0.33 RT`), arithmetic/saturating ops are typically `1 uOp / 3 cyc / 1.00 RT`, and multiply-like ops are `1 uOp / 5 cyc / 1.00 RT`; memory variants usually add one load uOp. Integration role: preserves legacy MMX modeling and canonical printer output across a large opcode surface. Risks/study notes: this file mixes normal memory stores, side effects, and many instruction families, so it is a dense reference for how llvm-mca categorizes old SIMD instructions.
