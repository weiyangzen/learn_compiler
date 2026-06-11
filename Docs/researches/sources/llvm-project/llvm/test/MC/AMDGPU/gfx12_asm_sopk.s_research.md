# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_sopk.s

Source group: `group-006816-08288b9e207c`
Grouped report: `Docs/researches/groups/group-006816-08288b9e207c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_sopk.s`
- Purpose: encoding coverage for `SOPK` scalar-immediate instructions on GFX12, including moves, conditional moves, arithmetic with 16-bit immediates, register access ops, and `s_call_b64`.
- Important symbols/configuration: tests `s_movk_i32`, `s_cmovk_i32`, `s_addk_co_i32`, `s_mulk_i32`, `s_getreg_b32`, `s_setreg_b32`, `s_setreg_imm32_b32`, `s_call_b64`, and `s_version`. `s_version` also checks symbolic OR-able constants like `UC_VERSION_GFX12`, `UC_VERSION_W32_BIT`, `UC_VERSION_W64_BIT`, and `UC_VERSION_MDP_BIT`. `hwreg(...)` coverage exercises named hardware registers such as `HW_REG_WAVE_MODE`, `HW_REG_WAVE_STATUS`, and `HW_REG_WAVE_SCHED_MODE`.
- Dependencies/integration role: RUN lines require identical behavior on `gfx1200` and `gfx1250`. The file validates the assembler’s immediate packing, destination/source register encoding, and `hwreg` macro lowering.
- Risks/study notes: `s_getreg_b32`/`s_setreg_*` are the dense part worth studying because they mix immediate field encoding with symbolic hardware-register aliases. `s_addk_co_i32` uses a different destination-encoding range than plain `s_movk_i32`, so alias/canonical-name drift would show up here first.
