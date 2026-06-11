# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopk.s

Source group: `group-006769-026d840937c5`
Grouped report: `Docs/researches/groups/group-006769-026d840937c5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopk.s`

This file tests GFX11 SOPK instructions, where a scalar destination/source is paired with a 16-bit immediate or encoded hardware-register selector. The harness is the same, but this file adds useful printer-normalization cases beyond raw integer immediates.

Important symbols and coverage:
- Covers arithmetic/move/compare-immediate forms such as `s_addk_i32`, `s_movk_i32`, `s_mulk_i32`, `s_cmovk_i32`, and the `s_cmpk_*` signed/unsigned families.
- Includes control/special forms: `s_call_b64`, `s_subvector_loop_begin`, `s_subvector_loop_end`, and `s_version`.
- Exercises `s_getreg_b32`, `s_setreg_b32`, and `s_setreg_imm32_b32`, showing `hwreg(...)` decoding/pretty-print. Notably, raw immediates like `0x1234` are printed back as structured `hwreg(52, 8, 3)`, and symbolic hardware registers such as `HW_REG_PERF_SNAPSHOT_PC_LO/HI` are accepted.
- Tests wait-counter immediate forms: `s_waitcnt_vmcnt`, `s_waitcnt_vscnt`, `s_waitcnt_expcnt`, `s_waitcnt_lgkmcnt`, all with `null` as the required first operand.

Dependencies and integration role:
- Depends on SOPK instruction encoders, immediate range handling, hwreg field decoding, AMDGPU special-register tables, and printer canonicalization.
- Acts as regression coverage for features where syntax normalization matters: decimal vs hex printing (`s_call_b64` / subvector loops), and hwreg symbolic formatting.

Risks and study notes:
- Printer canonicalization is a major behavior here; many checks are intentionally not byte-only but syntax-normalized output assertions.
- `s_getreg_b32` and `s_setreg_*` are good study points for AMDGPU’s packed hwreg encoding format.
- The waitcnt forms highlight an operand constraint that is enforced elsewhere by negative tests: source register must be `null`.
- The file mixes plain SOPK immediates with instructions that append extra literal words (`s_setreg_imm32_b32`), so it is a compact reference for variable-length SOPK encodings.
