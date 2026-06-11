# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx12.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx12.s`
- Purpose: gfx12 kernel-descriptor disassembly/roundtrip tests, focusing on new fields such as `.amdhsa_round_robin_scheduling` and different interpretation of `.amdhsa_inst_pref_size`. It covers both wave32 and wave64 configurations.
- Dependencies/integration/risk/study notes: Important printed comment bits now include `GLG_EN` and `IMAGE_OP`. Study note: this file is best read comparatively against gfx11/gfx1250 to see descriptor evolution.
