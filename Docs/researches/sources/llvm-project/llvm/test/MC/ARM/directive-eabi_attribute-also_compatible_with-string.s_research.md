# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-string.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-string.s`
Purpose: tests string-form nested compatibility attributes. Important payload `"\005Cortex-A7"` should decode as `Tag_CPU_name = Cortex-A7`; integration is attribute parser/decoder support for string-valued nested tags; risk is single-case coverage.
