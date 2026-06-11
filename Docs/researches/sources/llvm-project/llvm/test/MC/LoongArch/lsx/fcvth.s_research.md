# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcvth.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcvth.s`
Covers high-half FP widening convert ops `vfcvth.s.h` and `vfcvth.d.s`. It integrates with the disassembler’s half/high naming, which is easy to regress because low/high families are split across files.
