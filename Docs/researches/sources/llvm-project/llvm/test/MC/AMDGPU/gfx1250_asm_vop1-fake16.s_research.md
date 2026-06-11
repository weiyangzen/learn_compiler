# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1-fake16.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1-fake16.s`
Purpose: positive VOP1 coverage in fake-true16 mode, where half-precision-like ops are written without explicit lane suffixes. Important symbols are `-mattr=-real-true16`, new gfx1250 VOP1 mnemonics (`v_tanh_*`, `v_prng_b32`, bf16 transcendental/reciprocal family, bf8/fp8 converters, packed converters, `v_sat_pk4_*`, `v_permlane16_swap_b32`), and wide acceptance of scalar regs, special regs, literals, and inline constants. Dependencies are canonical `*_e32` spellings and literal encoding checks, including 64-bit literal expansion for some `v_mov_b64` cases. Integration role: validates parser behavior when real sub-dword lane syntax is disabled. Risk/study note: compare against the real-true16 file to see which operands become lane-qualified and which stay whole-register.
