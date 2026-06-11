# Research: sources/llvm-project/llvm/test/MC/ELF/leb128-err.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/leb128-err.s`
Negative tests for `.uleb128`/`.sleb128` requiring absolute expressions: undefined symbols, cross-section differences, and later-defined symbols in different sections must all fail. It clarifies where expression resolution is too relocatable for LEB encoding.
