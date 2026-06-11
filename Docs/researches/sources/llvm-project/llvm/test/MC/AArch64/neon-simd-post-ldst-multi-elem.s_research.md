# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-simd-post-ldst-multi-elem.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-simd-post-ldst-multi-elem.s`
Purpose: covers post-index forms of structured multi-register loads/stores: `ld1/ld2/ld3/ld4` and `st1/st2/st3/st4` with writeback via register or scaled immediate. Important symbols are the exact post-increment amounts per structure count and element width, and split handling of 64-bit vs 128-bit arrangements. Integration role is complementary to `neon-simd-ldst-multi-elem.s`, specifically targeting the writeback encoding bits; risk is that only multi-element base forms are exercised, not single-lane structures. Study note: the CHECK style here prints mnemonic and encoding on separate lines, which makes the writeback-specific bytes easier to inspect.
