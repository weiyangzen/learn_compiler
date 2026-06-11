# Research: sources/llvm-project/llvm/test/MC/ELF/pic-diff.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/pic-diff.s`
Tests PIC-style difference expression `baz - foo` where `foo` is in `.data`; relocation should target undefined `baz` with addend reflecting `foo`’s aligned offset. It is a subtle same-section/addend folding case.
