# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10-constant-bus.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10-constant-bus.s`
- Purpose: validates constant-bus restrictions on GFX10/GFX11 vector instructions, mixing accepted dual-scalar cases with expected assembler errors.
- Important symbols/config: `RUN` lines use `not llvm-mc` so both passing encodings and emitted constant-bus diagnostics are observable; covered instructions include `v_add_f32`, `v_med3_f32`, `v_div_fmas_*`, `v_mad_u64_u32`, 64-bit shifts, and the special-case free operand `null`.
- Integration/risk/study notes: this file is more about semantic resource accounting than raw opcode layout: literals, SGPRs, and implicit `VCC` usage all consume constant-bus slots differently. It is a key study aid for understanding why seemingly legal operand mixes fail on RDNA-era encoders.
