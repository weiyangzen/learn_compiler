# Research: sources/llvm-project/llvm/test/MC/ELF/diff2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/diff2.s`
Negative counterpart to `diff.s`: if `foo` moves to `.data` and `bar` stays in `.text`, the same expression is no longer relocatable. This file shows the section-locality precondition explicitly.
