# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp32.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp32.s`
Purpose: positive single-case encoding check for `fmmla z0.s, z1.s, z2.s` requiring `+sve,+f32mm` and explicitly rejecting plain AArch64 and `+sme` alone. Risk: this locks feature gating tightly; if SME later gains matching acceptance semantics, this test would need updating.
