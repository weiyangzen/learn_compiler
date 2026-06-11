# Research: sources/llvm-project/llvm/test/MC/AMDGPU/wavesize-feature-unsupported-target.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/wavesize-feature-unsupported-target.s`
- Purpose/config: regression that explicit wavefront-size attributes do not assert on targets that do not support the feature (`gfx1250`, `gfx900`) and that enabling both modes on `gfx1010` is accepted.
- Key coverage/integration/risk: uses simple `v_add_f64`, `v_cmp_eq_u32_e64`, and `v_cndmask_b32` cases to make sure unsupported feature flags degrade cleanly rather than crashing or misparsing.
