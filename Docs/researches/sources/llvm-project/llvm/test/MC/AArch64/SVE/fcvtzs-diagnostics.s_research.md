# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzs-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzs-diagnostics.s`
- Diagnostic coverage for signed FP-to-integer conversion `fcvtzs`.
- Rejects illegal narrowing to `.h` from `.s/.d` and invalid restricted predicates (`p8/m`).
- Study note: unlike plain `fcvt`, same-width forms such as `z0.h, z0.h` are legal in the positive file; this diagnostic file only targets the forbidden source-width combinations.
