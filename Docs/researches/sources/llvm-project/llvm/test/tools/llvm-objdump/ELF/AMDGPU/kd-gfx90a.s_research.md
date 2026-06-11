# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx90a.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx90a.s`
- Purpose: gfx90a descriptor roundtrip tests centered on `.amdhsa_accum_offset` and, in one variant, kernarg preload fields. It varies SGPR/VGPR counts and kernarg size while checking normalized disassembly.
- Dependencies/integration/risk/study notes: Important directives include `.amdhsa_accum_offset`, `.amdhsa_kernarg_size`, `.amdhsa_user_sgpr_kernarg_preload_length`, and `.amdhsa_user_sgpr_kernarg_preload_offset`. Study note: these cases show when extra descriptor fields become visible only if prerequisite sizes/offsets are set.
