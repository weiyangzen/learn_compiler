# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-invalid_tag.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-also_compatible_with-invalid_tag.s`
Purpose: checks invalid nested tag-number handling inside `Tag_also_compatible_with`. Important payload `"\074\001"` should warn that tag `60` is invalid; integration is attribute decoding edge-case coverage; risk is minimal scope.
