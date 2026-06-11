# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-vgpr.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-vgpr.s`
- Purpose: Companion to `kd-sgpr.s`, validating normalized `.amdhsa_next_free_vgpr` derived from hardware granulation rules. Three variants probe thresholds around 14/23/32 requested VGPR counts.
- Dependencies/integration/risk/study notes: The key observation is that printed `next_free_vgpr` is rounded up (for example 23 becomes 24). Useful when reasoning about descriptor pretty-printing versus programmer-supplied directive values.
