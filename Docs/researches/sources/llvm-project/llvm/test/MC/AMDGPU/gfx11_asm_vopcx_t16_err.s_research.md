# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_t16_err.s

Source group: `group-006802-ec617f9c6f0d`
Grouped report: `Docs/researches/groups/group-006802-ec617f9c6f0d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_t16_err.s`
- Purpose: negative MC test for real true16 mode. It proves that even with `+real-true16`, explicit `_e32` VOPC-X 16-bit forms using half-register selectors are still illegal.
- Important configuration: `llvm-mc -triple=amdgcn -mcpu=gfx1100 -mattr=+wavefrontsize64,+real-true16 -filetype=null`, again under `not` with `FileCheck`.
- Important symbols: the same compare family as above, but operands are written as `vN.h` and `vN.l`. This file also includes boolean aliases such as `v_cmpx_f_f16_e32`, `v_cmpx_t_f16_e32`, and `v_cmpx_tru_f16_e32`.
- Dependencies: parser support for `.h/.l` operand syntax, diagnostic emission, and rejection of DPP/quad-perm decoration on unsupported e32 true16 spellings.
- Integration role: keeps packed-half operand syntax from being accepted on the wrong encoding class; it complements the promotion tests by defining the forbidden surface.
- Risks: like the other error file, it is sensitive to exact error columns and message wording. Large opcode matrix gives good breadth but can be costly to maintain if canonical diagnostics move.
- Study notes: errors are all `invalid operand for instruction`, which suggests the assembler recognizes the mnemonic family but rejects the operand/encoding combination once `.h`/`.l` true16 selection is present.
