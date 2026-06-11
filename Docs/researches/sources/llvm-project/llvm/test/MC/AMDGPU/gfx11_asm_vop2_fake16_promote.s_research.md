# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_fake16_promote.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_fake16_promote.s`
Purpose: checks that fake16 operations on `gfx1200` are automatically promoted from invalid e32-style forms to encodable `e64` or `e64_dpp` forms instead of failing.
Important configuration: runs plain `llvm-mc` with `gfx1200` and `-real-true16`; `FileCheck` uses `--implicit-check-not=_e32` to ensure promotion away from e32 encodings.
Important symbols/patterns: examples cover plain, `dpp8`, and `quad_perm` forms for `v_add_f16`, `v_fmac_f16`, `v_ldexp_f16`, `v_max_num_f16`, `v_min_num_f16`, `v_mul_f16`, `v_sub_f16`, and `v_subrev_f16`; outputs explicitly become `*_e64` or `*_e64_dpp`.
Dependencies: depends on backend legalization/promotion logic, newer `gfx1200` instruction support, and canonical printer behavior for promoted encodings.
Integration role: bridges the gap between the fake16 rejection tests on `gfx1100` and later-GPU acceptance, showing that the assembler can salvage otherwise invalid forms by widening the encoding.
Risks/study notes: this file is especially ABI/tooling-relevant because it proves source compatibility can change across GPU generations via promotion rather than direct acceptance; `v_max_num_f16`/`v_min_num_f16` are notable since they are errors in the `gfx1100` fake16 negative file but valid/promoted here.
