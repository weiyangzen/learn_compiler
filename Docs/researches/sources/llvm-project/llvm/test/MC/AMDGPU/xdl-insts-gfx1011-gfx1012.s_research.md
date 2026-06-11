# Research: sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-gfx1011-gfx1012.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-gfx1011-gfx1012.s`
- Purpose/config: positive encoding coverage for `gfx1011`/`gfx1012` DPP and E32 XDL dot instructions.
- Key coverage/integration/risk: exercises `v_dot2c_f32_f16_*` and `v_dot4c_i32_i8_*` with quad permutes, row/bank masks, `bound_ctrl`, source neg/abs, and max VGPRs; main risk area is DPP modifier-bit encoding and canonical printback (`bound_ctrl:0` printing as `bound_ctrl:1`).
