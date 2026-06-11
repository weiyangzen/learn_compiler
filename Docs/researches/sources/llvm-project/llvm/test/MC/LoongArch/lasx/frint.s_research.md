# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/frint.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/frint.s`
Purpose: broad unary FP rounding-mode coverage for `xvfrintrne`, `xvfrintrz`, `xvfrintrp`, `xvfrintrm`, and plain `xvfrint`, each in `s` and `d`. Role: regression for the many FP round-to-integer opcode variants. Study note: naming follows the usual round-nearest/zero/plus/minus conventions.
