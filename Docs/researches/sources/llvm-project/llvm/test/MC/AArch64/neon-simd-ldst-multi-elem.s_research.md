# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-simd-ldst-multi-elem.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-simd-ldst-multi-elem.s`
Purpose: very large coverage file for structured multi-element `ld1/st1/st2/st3/st4` and matching `ld1` loads, including one-, two-, three-, and four-register lists, both explicit lists and hyphen range syntax, and both 64-bit and 128-bit arrangements. Important symbols are register-list canonicalization, structure counts, and size-specific encodings for `.8b/.16b/.4h/.8h/.2s/.4s/.1d/.2d`; config is `-triple=arm64 -mattr=+neon`. Integration role is major parser/encoder coverage for one of the most syntax-heavy AdvSIMD addressing families; risk is that only base-address forms are here, while post-index and lane forms are split to later files. Study note: this file is essential for understanding how LLVM canonicalizes register ranges like `{ v0.16b-v1.16b }`.
