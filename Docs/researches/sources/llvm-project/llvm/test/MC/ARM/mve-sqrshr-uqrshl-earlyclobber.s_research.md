# Research: sources/llvm-project/llvm/test/MC/ARM/mve-sqrshr-uqrshl-earlyclobber.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-sqrshr-uqrshl-earlyclobber.s`
Purpose: tiny negative test ensuring scalar `sqrshr` and `uqrshl` enforce the early-clobber-style rule that destination/accumulator register `Rda` cannot equal source register `Rm`. Dependencies/integration: it is purely diagnostic coverage for the ARMv8.1-M MVE assembler matcher, and its main value is preventing silent overlap acceptance regressions in a corner that is easy to miss in larger files.
