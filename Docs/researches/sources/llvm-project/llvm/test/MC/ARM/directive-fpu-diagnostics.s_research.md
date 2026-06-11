# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu-diagnostics.s`
Purpose: checks unknown `.fpu` names produce a precise diagnostic. Important symbol is `.fpu invalid`; integration is directive-name lookup; risk is tiny scope but useful parser guardrail.
