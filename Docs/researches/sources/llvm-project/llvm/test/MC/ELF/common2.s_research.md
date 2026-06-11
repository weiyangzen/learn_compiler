# Research: sources/llvm-project/llvm/test/MC/ELF/common2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/common2.s`
Demonstrates LLVM’s eager local-common placement: `.comm vimvardict,1,8` affects `.bss` size before later `.zero`/`.align`, producing size 8 instead of gas’s 9. Good study note for layout-order differences between assemblers.
