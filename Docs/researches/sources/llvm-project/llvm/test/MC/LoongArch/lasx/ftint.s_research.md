# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/ftint.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/ftint.s`
Purpose: extensive coverage for float-to-integer conversion instructions, including signed/unsigned, width-changing, rounding-mode-specific, packed `w.d` ternary forms, and low/high-half extraction variants. Role: regression for one of the densest LASX conversion namespaces. Study note: this file is especially useful for understanding suffix conventions like `intrne`, `intrz`, `intl`, and `inth`.
