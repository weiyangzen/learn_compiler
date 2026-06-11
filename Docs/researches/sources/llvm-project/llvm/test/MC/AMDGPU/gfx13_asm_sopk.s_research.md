# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopk.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopk.s`
Purpose: MC regression for GFX13 `SOPK` instructions, i.e. scalar ops with 16-bit immediates or compact control payloads.

Important symbols/configuration: covers `s_movk_i32`, `s_version`, `s_cmovk_i32`, `s_addk_co_i32`, `s_mulk_i32`, `s_getreg_b32`, `s_setreg_b32`, `s_setreg_imm32_b32`, and `s_call_i64`. It tests ordinary scalar destinations plus special destinations like `vcc_lo`, `exec_lo`, `m0`, `null`, and 64-bit pairs like `s[0:1]`, `s[104:105]`, `vcc`, `exec`. `s_getreg_b32`/`s_setreg_b32` also exercise `hwreg(...)` packing and named aliases such as `HW_REG_MODE` printing as `HW_REG_WAVE_MODE`. `s_version 0` disassembles canonically as `UC_VERSION_GFX7`.

Dependencies/integration role: depends on AMDGPU `hwreg` encoding tables, special-register numbering, and the disassembler’s canonical name tables. It validates both immediate packing and printer canonicalization for register/system-register instructions.

Risks/study notes: this is strong on positive encoding coverage but light on invalid `hwreg` fields, immediate range failures, or call-relocation semantics. The canonical rename behavior (`HW_REG_*` and `UC_VERSION_*`) is the main thing to remember when comparing assembler text to disassembler output.
