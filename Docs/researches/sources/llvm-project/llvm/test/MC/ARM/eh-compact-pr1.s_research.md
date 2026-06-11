# Research: sources/llvm-project/llvm/test/MC/ARM/eh-compact-pr1.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-compact-pr1.s`
Purpose: checks EHABI compact model 1, where unwind data lives in `.ARM.extab` and `.ARM.exidx` references it. Important symbol is `func1`, with `.save` and `.setfp` leading to extab bytes `419B0181 ...`; integration is personality-index selection and extab/exidx relocation wiring; risk is low flexibility due to exact byte checks.
