# Research: sources/llvm-project/llvm/test/MC/ELF/diff.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/diff.s`
Checks that `zed+(bar-foo)` is folded to a relocation against `zed` with addend `1` when `bar` and `foo` are in the same section. It demonstrates legal same-section difference folding inside a larger relocatable expression.
