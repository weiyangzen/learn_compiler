# Research: sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-err.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-err.s`
- Purpose/config: negative coverage for XDL-style dot-product and packed-fmac instructions on `gfx906` and `gfx908`.
- Key coverage/integration/risk: distinguishes “instruction not supported on this GPU” from “sdwa variant not supported” for `v_dot2c_*`, `v_dot4c_*`, `v_dot8c_*`, and `v_pk_fmac_f16`; protects feature gating for newer matrix/dot instructions.
