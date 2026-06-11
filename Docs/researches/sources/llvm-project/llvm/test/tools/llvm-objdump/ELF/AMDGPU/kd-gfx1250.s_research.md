# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx1250.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx1250.s`
- Purpose: gfx1250 kernel-descriptor tests extending the gfx12 family with fields like `.amdhsa_named_barrier_count` and commentary bits `ENABLE_DYNAMIC_VGPR`, `TCP_SPLIT`, `ENABLE_DIDT_THROTTLE`, `FLAT_SCRATCH_IS_NV`. It includes one defaultish case and one nontrivial field-populated case.
- Dependencies/integration/risk/study notes: Important semantic additions are named barriers and the default `reserve_xnack_mask 1` expectation. Good study target for newest visible descriptor-generation changes.
