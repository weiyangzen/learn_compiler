# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_fake16_promote.s

Source group: `group-006826-c28dbb0037c8`
Grouped report: `Docs/researches/groups/group-006826-c28dbb0037c8_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_fake16_promote.s`
- Purpose: verifies that fake16-mode operand combinations are promoted to `e64` / `e64_dpp` forms instead of assembling as `e32`.
- Important configuration: `gfx1200`, `-real-true16`, `-show-encoding`, with `--implicit-check-not=_e32` to ensure promotion actually happened.
- Important symbols/forms: promotion is checked for plain, `dpp8`, and `quad_perm` forms across `v_add_f16`, `v_ldexp_f16`, `v_max_num_f16`, `v_min_num_f16`, `v_mul_f16`, `v_sub_f16`, and `v_subrev_f16`.
- Dependencies: assembler canonicalization, widened encoding selection, DPP extension encoding, and exact printed mnemonic normalization such as `v_add_f16_e64_dpp`.
- Integration role: covers the fallback path used when fake16 narrow operand rules are exceeded by boundary operands like `v255`.
- Risks and study notes: the file proves promotion for sampled patterns, not for every VOP2 opcode; it is especially relevant if encoder selection order or fake16 legality checks are refactored.
