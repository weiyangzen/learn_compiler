# Research: sources/llvm-project/llvm/test/MC/AsmParser/reassign.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/reassign.s`
Confirms repeated `.set foo, bar` on a global text symbol doesn’t trip invalid reassignment diagnostics. It distinguishes legal rebindings from forbidden redefinitions.
