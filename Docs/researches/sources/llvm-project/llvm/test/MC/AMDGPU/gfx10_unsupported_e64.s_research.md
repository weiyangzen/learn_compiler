# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e64.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e64.s`
Single-case negative test asserting `v_swap_b32_e64` is not supported on gfx10. Its value is narrow but useful: it isolates one format restriction and keeps failure localization obvious if `e64` enablement or opcode classification changes.
