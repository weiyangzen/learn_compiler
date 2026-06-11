# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/fmaxa.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/fmaxa.s`
Purpose: tests `xvfmaxa.{s,d}`, the absolute-value max family. Role: guards an easily confused neighbor of regular `fmax`. Study note: the mnemonic distinction is small but encoding-distinct, so this file prevents silent predicate/opcode mixups.
