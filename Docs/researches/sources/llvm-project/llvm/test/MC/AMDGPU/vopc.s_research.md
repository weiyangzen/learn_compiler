# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vopc.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vopc.s`
- Purpose/config: baseline VOPC encoding coverage for Tahiti (`SICI`) and Tonga (`VI`) using `-show-encoding`.
- Key coverage/integration/risk: checks generic compare forms across `f32/f64/i32/i64`, inline immediates, literals, SGPR/VGPR sources, max VGPR numbers, and forced `_e32` spelling; comments show remaining TODO gaps, so it is foundational rather than exhaustive.
