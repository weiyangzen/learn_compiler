# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mtbuf_err.s

Source group: `group-006766-ac4ed9b1da75`
Grouped report: `Docs/researches/groups/group-006766-ac4ed9b1da75_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mtbuf_err.s`
- Focused negative MTBUF test for invalid `null` resource operands on GFX11. It uses `not llvm-mc ... -filetype=null` with `NOGFX11` checks for diagnostic locations.
- It covers both load/store and both regular/`d16` spellings, across all arities `x`, `xy`, `xyz`, `xyzw`, using a common invalid pattern: `v0, null, s1 offen`.
- Important configuration is the shared operand shape, which isolates one validator rule: `null` is not a legal buffer resource operand here.
- Dependencies are the AMDGPU MC operand checker and its diagnostic column reporting.
- Integration role: narrow regression guard ensuring a rejected operand class stays rejected consistently across all MTBUF mnemonic variants.
- Risks: small scope by design. It does not explore other invalid combinations like bad register widths, illegal formats, or modifier conflicts, so it complements rather than replaces the broader `gfx11_asm_mtbuf.s` matrix.
- Study note: useful for spotting that alias and non-alias families are expected to funnel through the same operand validation path.
