# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_flat.s

Source group: `group-006757-85f0c48b31df`
Grouped report: `Docs/researches/groups/group-006757-85f0c48b31df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_flat.s`
- Purpose: positive encoding coverage for GFX10 FLAT/GLOBAL/SCRATCH memory instructions, with emphasis on atomic operations and modifier bits.
- Important symbols/config: `gfx1010` with both wavefront sizes; sections mention `ENC_FLAT`; tests cover `flat_atomic_*`, `global_atomic_*`, `flat_load_*`, `flat_store_*`, `global_load_*`, `scratch_load_*`; modifiers include `dlc`, `glc`, `slc`, `lds`, `off`, and signed `offset:` extremes.
- Dependencies: FLAT/global/scratch instruction encoders, operand packing for VGPR/SGPR address forms, cache-control and LDS-routing bits.
- Integration role: ensures the backend emits correct encodings for a wide spread of memory op variants and address spaces on GFX10, including newer atomics like `fcmpswap`, `fmin`, and `fmax`.
- Risks: this is representative rather than exhaustive; many near-duplicate checks make it easy to miss a wrong expected byte; offset-boundary coverage is present only for a few atomics.
- Study notes: compare `flat_*` vs `global_*` pairs to see how the same opcode family changes control bits for address-space flavor; `glc` introduces a return VGPR form for some atomics, while `dlc` and `slc` toggle separate cache bits.
