# Research: sources/llvm-project/llvm/test/MC/AMDGPU/dl-insts-err.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/dl-insts-err.s`
Purpose: negative MC test for data-lane/vector-dot instruction parsing and GPU gating. It drives `llvm-mc` under multiple `-mcpu` values and checks that unsupported instructions (`v_fmac_f32`, `v_xnor_b32`, `v_dot*`) and malformed modifiers (`op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`) fail with exact diagnostics. Dependencies are the AMDGPU assembler, GPU feature tables, and FileCheck line-relative matching. Integration role: locks down operand validation, modifier syntax, constant-bus restrictions, and generation-specific enablement (notably special handling for `gfx906/gfx908` and `gfx1013`). Risks/study notes: very diagnostic-string-sensitive; `FIXME-GFX906` cases document known gaps, so behavior here is both spec and bug-tracker coverage.
