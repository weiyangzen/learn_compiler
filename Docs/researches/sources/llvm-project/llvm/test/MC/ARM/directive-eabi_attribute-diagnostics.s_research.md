# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-diagnostics.s`
Purpose: exercises parser diagnostics for `.eabi_attribute` syntax, unknown names, type mismatches, missing commas, and deprecated/old tag names. Important symbols include `Tag_unknown_name`, numeric expressions, string-vs-integer mismatches, and `Tag_compatibility`; integration is directive frontend robustness; risk is diagnostic-order brittleness.
