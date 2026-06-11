# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-integer.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-integer.s`
Purpose: tests integer-form encoding of `Tag_also_compatible_with`. Important payload `"\015\001"` should decode as `Tag_PCS_config = 1`; integration is `llvm-readobj -A` decoding of nested attribute data; risk is narrowly focused on one valid integer subattribute.
