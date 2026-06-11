# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_smem_err.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_smem_err.s`
- Purpose: negative SMEM coverage for invalid `null` operands.
- Important symbols/config: all cases use `null` where a resource/base operand is required, across `s_atc_probe_buffer`, `s_buffer_load_*`, `s_buffer_prefetch_data`, and alias spellings like `s_buffer_load_dwordx*`.
- Dependencies/integration: validates operand-class checking on SMEM/buffer instructions, including canonical and alias mnemonics.
- Risks: narrow error surface, but important because permissive handling of `null` elsewhere in SMEM could leak into invalid positions.
- Study notes: complements the positive SMEM suite by showing that `null` support is selective: allowed for some destinations, rejected for buffer/resource bases.
