# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopcx_fake16_err.s

Source group: `group-006851-de79527e1828`
Grouped report: `Docs/researches/groups/group-006851-de79527e1828_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopcx_fake16_err.s`
- Purpose: negative test ensuring fake16 mode rejects unsupported `*_f16_e32` operand combinations and rejects DPP modifiers on those forms.
- Important symbols/configuration: `RUN:` uses `not llvm-mc`, `-filetype=null`, `gfx1200`, `-real-true16`, and `+wavefrontsize64`, then matches diagnostics with FileCheck and `--implicit-check-not=error`.
- Checked behavior: plain `v_cmpx_*_f16_e32` forms with whole-register operands such as `v1, v255` or `v255, v2` are expected to fail with `operands are not valid for this GPU or mode`; attaching `dpp8:[...]` or `quad_perm:[...]` is expected to fail earlier with `invalid operand for instruction`.
- Dependencies/integration role: this is parser/diagnostic coverage for the AMDGPU MC frontend. It complements the positive fake16 promotion test by pinning down failure modes that must not silently assemble.
- Risks: diagnostic tests are brittle because they depend on exact wording and source columns (`:[[@LINE-1]]:...`). The visible coverage is focused on e32 fake16 cases only, so other invalid combinations are outside this file.
- Study notes: the split between “mode invalid” and “invalid operand” is intentional and useful when tracing where validation happens in the assembler pipeline.
