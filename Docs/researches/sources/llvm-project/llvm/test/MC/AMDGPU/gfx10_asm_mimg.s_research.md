# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mimg.s

Source group: `group-006757-85f0c48b31df`
Grouped report: `Docs/researches/groups/group-006757-85f0c48b31df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mimg.s`
- Purpose: large positive encoding suite for GFX10 MIMG instructions: loads/stores, atomics, sampling, gather, LOD/resinfo, `a16`, `g16`, `tfe`, `lwe`, and dimension-dependent address packing.
- Important symbols/config: `llvm-mc -show-encoding` on `gfx1010`; core mnemonics include `image_load*`, `image_store*`, `image_atomic_*`, `image_sample*`, `image_gather4*`, `image_get_lod`, `image_get_resinfo`; dimension spellings cover aliases (`1D`, `2D`, `3D`, `CUBE`) and canonical `SQ_RSRC_IMG_*`; modifiers include `unorm`, `glc`, `slc`, `dlc`, `a16`, `tfe`, `lwe`, `r128`, `d16`, `g16`.
- Dependencies: AMDGPU MIMG parser/encoder, resource/sampler operand rules (`s[base:base+7]`, sampler `s[...]`), variable-length VADDR packing, FileCheck golden encodings.
- Integration role: this is a broad ABI-relevant conformance set for image instruction text syntax and binary encoding on GFX10, especially where operand count depends on dimension and modifier bits.
- Risks: the file is dense and manual reasoning is hard; there is an explicit `FIXME` noting the `r128` test is conceptually wrong because it assumes a 128-bit `SRSRC`; some checks verify assembler permissiveness such as “wider than required vaddr registers are accepted,” which may hide stricter semantic expectations elsewhere.
- Study notes: good anchors are the `image_atomic_fcmpswap` matrix, which shows how destination width, address width, `a16`, and dimension interact, and the `image_sample_*` families, which reveal how extra coordinate/gradient/offset operands extend the encoded instruction length.
