# Research: sources/llvm-project/llvm/test/MC/ARM/arm-qualifier-diagnostics.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-qualifier-diagnostics.s`
Purpose: verifies `.n` narrow qualifier is rejected in ARM mode with the intended diagnostic instead of a generic parse failure. Important symbols/config: unified syntax, symbol `function`, triple `armv7-eabi`, and `ldr.n`; integration role: parser/diagnostic quality test for mode-specific instruction qualifiers; risk/study note: the paired `CHECK-NOT` lines explicitly prevent a regression to “unexpected token” parsing.
