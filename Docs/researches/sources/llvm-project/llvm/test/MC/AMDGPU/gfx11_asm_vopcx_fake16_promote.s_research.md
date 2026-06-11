# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_fake16_promote.s

Source group: `group-006802-ec617f9c6f0d`
Grouped report: `Docs/researches/groups/group-006802-ec617f9c6f0d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_fake16_promote.s`
- Purpose: positive MC encoding test showing that unsuffixed fake16 compare mnemonics are promoted to legal `_e64` or `_e64_dpp` encodings on GFX11 when `-real-true16` is set.
- Important configuration: `llvm-mc ... -mattr=-real-true16,+wavefrontsize64 -show-encoding` with `FileCheck` on the printed canonical mnemonic and byte encoding.
- Important symbols: `v_cmpx_class_f16`, `v_cmpx_eq/ge/gt/le/lg/lt_*`, `v_cmpx_ne_*`, and floating-point predicate aliases like `neq/nge/ngt/nle/nlg/nlt/o/u`. DPP variants canonicalize to `_e64_dpp`; `quad_perm` prints default `row_mask:0xf bank_mask:0xf`.
- Dependencies: assembler alias resolution, AMDGPU instruction selection between e32/e64 spellings, DPP encoding support, and stable byte encodings.
- Integration role: verifies the legalization/promotion path instead of rejecting the mnemonic, which is important for source compatibility when true 16-bit operand selection is disabled.
- Risks: encoding-byte checks are intentionally strict and will churn on backend encoding changes; alias canonicalization text is also part of the contract here.
- Study notes: every visible case promotes to an e64-class form; there is no half-lane syntax in this file, so promotion here is mode-driven rather than operand-lane-driven.
