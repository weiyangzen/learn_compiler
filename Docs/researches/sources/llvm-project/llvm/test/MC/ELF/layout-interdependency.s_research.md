# Research: sources/llvm-project/llvm/test/MC/ELF/layout-interdependency.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/layout-interdependency.s`
Stress test for mutually dependent `.fill` expressions whose validity depends on converged layout; adding an optional gap should flip one expression negative and error. It is about iterative layout convergence and correct failure once expressions settle.
