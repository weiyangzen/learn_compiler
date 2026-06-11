# Research: sources/llvm-project/llvm/test/MC/X86/line-table-sections.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/line-table-sections.s`
Purpose: regression for `.loc` state leaking across section boundaries and creating bogus line-table relocations. Important symbols/config: `.file 1 "fail.cpp"`, trailing `.loc`, then switch to `.other_section`; `CHECK-NOT: RELOCATION RECORDS`. Integration role: ties debug-line emission to section bookkeeping; risk is stale debug-location state causing relocation pollution in later sections.
