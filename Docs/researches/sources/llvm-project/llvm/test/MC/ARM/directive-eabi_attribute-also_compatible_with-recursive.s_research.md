# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-recursive.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-recursive.s`
Purpose: ensures recursive `Tag_also_compatible_with` definitions are diagnosed. Important payload `"\101\006\017"` encodes tag 65 recursively; integration is decoder-side cycle prevention; risk is narrow but protects against malformed metadata handling.
