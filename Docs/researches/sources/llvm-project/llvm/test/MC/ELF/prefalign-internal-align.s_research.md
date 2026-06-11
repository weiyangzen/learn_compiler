# Research: sources/llvm-project/llvm/test/MC/ELF/prefalign-internal-align.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/prefalign-internal-align.s`
Checks that a `.p2align` inside a `.prefalign` body does not cause oscillating layouts and converges in three passes. It is another algorithmic-stability regression, now with debug locations and multiple sections.
