# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mov-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mov-diagnostics.s`
Purpose: broad negative coverage for SVE `mov` forms: scalar-to-Z copies, predicated copies from GPR/SIMD scalar lanes, immediates, lane-extract forms, and movprfx hazards. Important rules include allowed scalar widths by destination element size, immediate representability ranges, lane bounds by element width, unpredicated Z-to-Z only for `.d`, and many follow-on unpredictability cases after `movprfx`. Risk: this is one of the densest semantic test files in the set because `mov` spans many aliases and encoding families.
