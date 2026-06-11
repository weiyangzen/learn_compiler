# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-simd-ldst.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-simd-ldst.s`
- Purpose: very large coverage test for AdvSIMD/NEON structured load/store syntax and encodings, including multiple structures (`ld1/st1` through `ld4/st4`), post-increment forms, replicate loads (`ld1r`-`ld4r`), lane loads/stores, and verbose ARM syntax equivalents.
- Important symbols/config: runs with `-mattr=neon -output-asm-variant=1 -show-encoding`; labels partition cases (`_ld1st1_multiple`, `_ld2st2_multiple`, `ld3r`, `_ld1`, `verbose_syntax`, etc.).
- Dependencies: NEON parser, register-list parser, lane-index parser, post-index immediate/register handling, printer variant 1 formatting, and encoder support for many structured memory opclasses.
- Integration role: core regression suite for one of the densest AArch64 syntax areas; also verifies that compact dotted syntax and verbose `{ vN.T }` syntax round-trip to the same encodings.
- Risks: highly brittle to printer whitespace/case changes; sheer size makes maintenance expensive and obscures isolated failures; coverage is wide but mostly positive-path.
- Study notes: the file is organized by operand family. The repeated verbose-syntax block is important because it proves alternate accepted spellings, not new instruction classes.
