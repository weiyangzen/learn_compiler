# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-errors.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-errors.s`
Negative SFrame tests: non-default return-address register, CFA offset changes without base register, and CFA based on a non-SP/FP register must prevent FDE/FRE generation. It documents the subset of CFI that SFrame can represent.
