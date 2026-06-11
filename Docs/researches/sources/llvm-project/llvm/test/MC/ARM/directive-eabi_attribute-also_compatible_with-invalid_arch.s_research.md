# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-invalid_arch.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-invalid_arch.s`
Purpose: verifies warning behavior when a nested `Tag_CPU_arch` value inside `Tag_also_compatible_with` is invalid. Important payload is `"\006\143"`; integration is attribute decoder validation rather than assembler parsing; risk is warning-text specificity.
