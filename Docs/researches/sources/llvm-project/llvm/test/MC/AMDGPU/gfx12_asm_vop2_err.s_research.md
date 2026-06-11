# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_err.s

Source group: `group-006826-c28dbb0037c8`
Grouped report: `Docs/researches/groups/group-006826-c28dbb0037c8_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_err.s`
- Purpose: negative tests for instructions that should not accept DPP forms on GFX12.
- Important configuration: single `gfx1200` `llvm-mc` error run with `FileCheck` sorted error assertions.
- Important symbols/forms: all cases use `v_pk_fmac_f16` or `v_pk_fmac_f16_dpp` with `quad_perm`, `row_mask`/`bank_mask`, or `dpp8`.
- Dependencies: assembler diagnostics and exact error text matching.
- Integration role: distinguishes parser-level rejection (`not a valid operand`) from explicit feature rejection (`dpp variant of this instruction is not supported`).
- Risks and study notes: highly diagnostic-string-coupled; useful when changing opcode eligibility tables or mnemonic aliasing.
