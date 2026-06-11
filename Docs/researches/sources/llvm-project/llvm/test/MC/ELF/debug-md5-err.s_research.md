# Research: sources/llvm-project/llvm/test/MC/ELF/debug-md5-err.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/debug-md5-err.s`
Negative/diagnostic coverage for `.file ... md5 ...` syntax: missing keyword, bad tokenization, missing file number, and checksum consistency warning. It documents that checksum usage is syntax- and table-consistency-sensitive.
