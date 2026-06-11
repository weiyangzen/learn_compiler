# Research: sources/llvm-project/llvm/test/MC/ELF/relax-recompute-align.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relax-recompute-align.s`
Tests that when a jump relaxes and shifts later code, intervening `.align` padding is recomputed so another branch can still use a short encoding. It captures a subtle multi-pass optimization/correctness dependency.
