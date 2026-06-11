# Research: sources/llvm-project/llvm/test/MC/AMDGPU/unknown-target-cpu.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/unknown-target-cpu.s`
- Purpose: Checks default behavior when no explicit `-mcpu` is given: common instructions still assemble, unsupported target-specific ones fail.
- Important symbols/config: Positive examples `v_cmp_lt_f32`, `v_cndmask_b32`, `v_lshr_b32`; negative example `v_mac_legacy_f32`.
- Dependencies: Default-subtarget selection in `llvm-mc`.
- Integration role: Prevents overly permissive or overly restrictive default target behavior in the assembler.
- Risks: Changing default feature sets can silently alter which instructions assemble without `-mcpu`.
- Study notes: Useful to identify the “generic AMDGCN” contract exposed by the MC layer.
