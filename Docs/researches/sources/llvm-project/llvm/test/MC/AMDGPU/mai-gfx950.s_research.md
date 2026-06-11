# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx950.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx950.s`
- Purpose: exhaustive MC-layer encoding/acceptance test for GFX950 MAI instructions, especially MFMA, scaled MFMA, `v_mfma_ld_scale_b32`, integer MFMA, and SMFMAC variants.
- Important configuration: `llvm-mc -triple=amdgcn -mcpu=gfx950 -show-encoding` must accept and print exact encodings; `gfx942`, `gfx90a`, and `gfx1010` must reject the same mnemonics with `instruction not supported on this GPU`.
- Important symbols/operands: `cbsz`, `blgp`, `abid`, `op_sel`, `op_sel_hi`, `a[...]` accumulator tuples, `v[...]` VGPR tuples, inline constant `1.0`, and mixed-width FP8/BF8/FP6/BF6/FP4 cases. The comments define the semantic mapping of `cbsz`/`blgp` values to source element formats.
- Dependencies/integration: depends on AMDGPU assembler parsing, register-class validation, operand-width rules, and exact encoder bit placement for MAI/SMFMAC opcodes. It is effectively a conformance test for new GFX950 instruction forms.
- Risks/study notes: coverage is broad but very pattern-heavy, so maintenance is brittle; a small encoding rule change will fan out widely. Visible gaps are acknowledged by `FIXME: Test neg, clamp`. There are also duplicate cases and one visibly truncated encoding comment near the corrected-width `v_mfma_scale_f32_16x16x128_f8f6f4` `cbsz:2 blgp:3` case, which makes that assertion easy to mistrust during debugging.
