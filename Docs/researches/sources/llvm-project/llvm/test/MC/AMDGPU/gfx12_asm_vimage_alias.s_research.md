# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vimage_alias.s

Source group: `group-006819-90c1122047ac`
Grouped report: `Docs/researches/groups/group-006819-90c1122047ac_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vimage_alias.s`
- Purpose: alias/canonicalization test for GFX12 image mnemonics. It verifies that accepted shorthand spellings assemble to the same encodings and print back as canonical LLVM mnemonics.
- Configuration: same MC pipeline as the main image test, but focused on alias spellings only.
- Important symbols covered: BVH aliases without the `image_` prefix (`bvh*_intersect_ray`) and atomic aliases such as `image_atomic_add`, `dec`, `inc`, `sub`, `smax`, `smin`, `umax`, `umin`, `fmax`, `fmin`, `max_num_flt`, `min_num_flt`.
- Dependencies/integration: depends on the same AMDGPU asm parser/printer tables as `gfx12_asm_vimage.s`, but specifically exercises mnemonic alias resolution rather than operand encoding breadth.
- Integration role: protects user-facing assembly compatibility and canonical pretty-printing. This matters because frontend tools or existing shader sources may use older or shorter spellings while LLVM normalizes them.
- Risks and gaps: coverage is intentionally narrow. Most aliases are only tested in one 1D scalar form, so the file proves name mapping, not full semantic parity across all modifiers and dimensions.
- Study notes: use this file to identify canonical LLVM names: unsigned/signed/float distinctions are normalized to suffixes like `_uint`, `_int`, and `_flt`.
