# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopcx_fake16_promote.s

Source group: `group-006851-de79527e1828`
Grouped report: `Docs/researches/groups/group-006851-de79527e1828_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopcx_fake16_promote.s`
- Purpose: promotion test showing that, in fake16 mode, certain `v_cmpx_*_f16` spellings are automatically assembled as `_e64` or `_e64_dpp` encodings instead of failing.
- Important symbols/configuration: `RUN:` uses `gfx1200`, `-real-true16`, `+wavefrontsize64`, and `-show-encoding`. The visible matrix covers many `f16/i16/u16` compare predicates for plain, `dpp8`, and `quad_perm` forms.
- Canonicalization behavior: source like `v_cmpx_eq_f16 v1, v255` prints back as `v_cmpx_eq_f16_e64 ...`; DPP8 and quad-perm variants print as `_e64_dpp`, with quad-perm forms also materializing canonical `row_mask:0xf bank_mask:0xf`.
- Dependencies/integration role: exercises MC-side instruction selection/canonical printing when the frontend must upgrade source syntax into a wider encoding to preserve legality. This is directly relevant to encoding stability and user-visible assembler behavior.
- Risks: promotion behavior can be surprising if backend legality rules change; this file locks in current canonical spellings and byte layouts, so unrelated printer changes may break it. It does not check decoder/disassembler symmetry.
- Study notes: this file pairs naturally with `gfx12_asm_vopcx_fake16_err.s`: one captures cases that should promote, the other cases that must remain hard errors.
