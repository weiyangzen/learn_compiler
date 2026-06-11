# Research: sources/llvm-project/llvm/test/MC/ELF/common-error2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/common-error2.s`
Same underlying rule as the previous file, but with `.set` before `.comm`, proving deferred resolution still rejects common-symbol arithmetic. Together they test both declaration orders.
