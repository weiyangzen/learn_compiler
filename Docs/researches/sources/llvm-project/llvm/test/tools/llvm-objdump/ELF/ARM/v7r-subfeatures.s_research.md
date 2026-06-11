# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7r-subfeatures.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7r-subfeatures.s`
Purpose: checks ARMv7-R behavior where Thumb divide is implied but ARM divide remains optional; the file even notes the ambiguity in a FIXME. Symbols `div_arm` and `div_thumb` show ARM side should remain `<unknown>` while Thumb decodes. Integration role is documenting current policy; risk is that future policy changes will intentionally break this test.
