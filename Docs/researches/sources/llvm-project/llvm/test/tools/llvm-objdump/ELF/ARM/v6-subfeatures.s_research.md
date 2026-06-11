# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-subfeatures.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-subfeatures.s`
Purpose: positive counterpart to the negative VFP2 test, proving `.eabi_attribute Tag_FP_arch, 2` allows `vadd.f32` to decode. Integration role is object-attribute-based feature acceptance; risk is attribute numbering/interpretation drift.
