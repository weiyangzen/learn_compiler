# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-cantunwind.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-cantunwind.s`
Purpose: positive test for `.cantunwind` producing `EXIDX_CANTUNWIND` in `.ARM.exidx`. Important symbol is `func1`; integration is direct EHABI entry emission without extab and with `R_ARM_PREL31 .text`; risk is single-case scope.
