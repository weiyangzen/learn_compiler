# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_err.s

Source group: `group-006792-819124932f22`
Grouped report: `Docs/researches/groups/group-006792-819124932f22_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_err.s`
Purpose: negative assembler diagnostics for illegal `op_sel`/`op_sel_hi` use on packed 4-bit and 8-bit dot-product opcodes.

Important symbols/configuration: the `RUN` line uses `not llvm-mc ... -filetype=null 2>&1` and `FileCheck --implicit-check-not=error:` to require failure only where expected. The file systematically enumerates all `op_sel` and `op_sel_hi` combinations for `v_dot4_i32_iu8`, `v_dot4_u32_u8`, and `v_dot8_u32_u4`, each expected to produce `error: not a valid operand.` at the modifier location.

Dependencies: parser-side operand validation, diagnostic location reporting, and `FileCheck` line-number interpolation via `:[[@LINE-1]]`.

Integration role: complements the positive files by proving the assembler rejects modifiers that are architecturally unsupported for 4/8-bit packed dot instructions.

Risks: diagnostics are intentionally generic; if LLVM improves wording or column positions, this test may need churn without a semantic backend change. Coverage is focused on modifier illegality, not on other malformed operand classes.

Study notes: this file documents an important rule more clearly than the positive tests do: dot opcodes with packed 4- or 8-bit data must not accept `op_sel` or `op_sel_hi`.
