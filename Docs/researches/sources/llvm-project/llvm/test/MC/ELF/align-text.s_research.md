# Research: sources/llvm-project/llvm/test/MC/ELF/align-text.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/align-text.s`
Verifies that an explicit `.text` directive does not inject alignment by itself; two one-byte zeros around `.text` still produce a 2-byte section. Important configuration is the default `.text` alignment remaining 4 while content size stays 2, showing section alignment metadata is distinct from inserted padding.
