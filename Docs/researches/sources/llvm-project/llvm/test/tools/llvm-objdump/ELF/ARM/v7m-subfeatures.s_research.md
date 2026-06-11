# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-subfeatures.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-subfeatures.s`
Purpose: positive Thumb M-profile feature test for VFP4 and Thumb `udiv`, driven by CPU arch/profile and FP attributes. Key config is `Tag_CPU_arch`, `Tag_CPU_arch_profile`, and `Tag_FP_arch`. Integration role is combined attribute decoding across core/profile/FP; risk is multi-attribute interaction bugs.
