# Research: sources/llvm-project/llvm/test/MC/AMDGPU/dl-insts.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/dl-insts.s`
Purpose: positive encoding test for DL-related AMDGPU instructions across `gfx906/gfx908`. Important symbols are `v_fmac_f32`, `v_xnor_b32`, their `e64`/`dpp`/`sdwa` forms, and VOP3P dot-product instructions with exhaustive modifier coverage (`op_sel`, `op_sel_hi`, `clamp`, `neg_lo`, `neg_hi`). Dependencies are `llvm-mc -show-encoding`, AMDGPU operand encoders, inline-literal handling, DPP/SDWA syntax, and FileCheck byte matching. Integration role: acts as a dense ABI-level contract for opcode numbers, operand packing, literal encodings, and modifier bit layout. Risks/study notes: broad combinatorial coverage means even small encoder refactors can break many lines; this file is a good map of how modifier bits land in the final 8-byte encoding.
