# Research: sources/llvm-project/llvm/test/MC/AMDGPU/ds_gws_sgpr_err.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/ds_gws_sgpr_err.s`
Purpose: negative test proving DS GWS instructions require VGPR-like operands, not SGPRs. Important symbols are `ds_gws_barrier`, `ds_gws_init`, `ds_gws_sema_br`, and `ds_gws_sema_v`, each fed SGPR or SGPR-pair operands. Dependencies are operand-class validation in the AMDGPU assembler and consistent `invalid operand for instruction` diagnostics across several GPUs. Integration role: closes an operand-class hole that could otherwise permit semantically invalid LDS/GWS syntax. Risks/study notes: small but important because GWS mnemonics also use the token `gds`, which can interact with expression parsing elsewhere.
