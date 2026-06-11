# Research: sources/llvm-project/llvm/test/MC/AMDGPU/literalv216.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/literalv216.s`
Positive and negative coverage for packed VOP2/VOP3 half-precision literal support on `gfx900` and `gfx1010`. It checks inline half constants, integer literals, raw 32-bit literals, lossless vs non-lossless floating-point conversion for `f16` forms, and packed instruction families such as `v_pk_add_*`, `v_pk_fma_f16`, `v_pk_mad_i16`, `v_pk_ashrrev_i16`, plus the special packed VOP2 `v_pk_fmac_f16`. The integration role is to pin the post-GFX10 extension where packed instructions gained literal support and encoding behavior that GFX9 lacks. Risk: many tests rely on exact canonical print forms, especially where the same numeric token can be interpreted as `f16`, `u16`, or raw `u32`.
