# Research: sources/llvm-project/llvm/test/MC/ELF/relax-branch-align.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relax-branch-align.s`
Regression where branch relaxation growth interacts with `.p2align`; after fresh-offset recomputation the backward jump should remain short. It is a precise test of fused relaxation + alignment recomputation.
