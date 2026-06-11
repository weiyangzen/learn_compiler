# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/setanyeqz.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/setanyeqz.s`
Purpose: verifies `xvsetanyeqz.{b,h,w,d}`, the “any element equals zero” FCC-setting family. Role: completes the aggregate predicate coverage alongside `setallnez.s`. Study note: these aggregate FCC instructions are easy decoder-table neighbors, so explicit per-width tests matter.
