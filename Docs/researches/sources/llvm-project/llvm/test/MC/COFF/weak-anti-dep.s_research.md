# Research: sources/llvm-project/llvm/test/MC/COFF/weak-anti-dep.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/weak-anti-dep.s`
Purpose: tests `.weak_anti_dep` emission, including a cycle between `r1` and `r2`. Important symbols are `a=b`, `r1=r2`, `r2=r1`; integration is `WeakExternal` aux records using `AntiDependency` search semantics, with risk around cycles and ensuring referenced symbols still exist in the table.
