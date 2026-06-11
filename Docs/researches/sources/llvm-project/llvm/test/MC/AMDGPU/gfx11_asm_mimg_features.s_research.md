# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg_features.s

Source group: `group-006766-ac4ed9b1da75`
Grouped report: `Docs/researches/groups/group-006766-ac4ed9b1da75_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg_features.s`
- Positive GFX11 MIMG feature/encoding test. `llvm-mc -show-encoding` output is checked with `GFX11`, so this file locks both accepted syntax and exact emitted bytes.
- Coverage is broad: image atomics, BVH ray intersection, gather/sample families, `image_get_lod`, `image_get_resinfo`, `image_load*`, `image_msaa_load`, and `image_store*`. It exercises both plain VGPR ranges and packed operand-list syntax like `[v32, v16, ...]`.
- Important symbols/configuration: `dim:SQ_RSRC_IMG_*` plus shorthand aliases like `dim:1D_ARRAY`; cache/modifier bits `glc`, `slc`, `dlc`; data-format flags like `d16`, `r128`, `unorm`; and address-size-sensitive forms such as `a16`.
- Dependencies are the AMDGPU assembler/parser, encoder, and pretty-printer. Because `FileCheck` matches the reprinted mnemonic and byte array, changes in canonical formatting or alias normalization will surface here.
- Integration role: binary-tooling regression coverage for GFX11 MIMG encodings. These tests pin opcode selection, modifier bit placement, operand packing, and dimension-dependent coordinate count.
- Risks: there is an explicit `FIXME` noting the `r128` test is semantically incorrect because it assumes a 128-bit `SRSRC`; that makes one case knowingly weak as a correctness oracle. The file also mixes canonical and alias spellings, so printer normalization changes can be noisy.
- Study note: this file is useful for inferring operand arity by image dimension. The accepted coordinate tuple lengths are encoded directly by the examples and often vary subtly across `1D`, `2D_ARRAY`, `3D`, `CUBE`, and `*_MSAA*`.
