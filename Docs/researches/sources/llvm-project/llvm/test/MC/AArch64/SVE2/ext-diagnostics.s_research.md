# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ext-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ext-diagnostics.s`
Purpose: negative tests for SVE2 `ext`, covering illegal element widths, immediate bounds, malformed vector lists, mismatched suffixes, and MOVPRFX incompatibility. Important symbols are the vector-list forms `{ z1.b, z2.b }`, immediate range `[0,255]`, and checks for exact diagnostics like “vector register expected” or “mismatched register size suffix.” Integration role is operand-shape validation for a more complex syntax than plain triadic ops; risk is that parser refactors can change which diagnostic fires first. Study note: this file shows `ext` only accepts `.b` and exactly two consecutive-like Z registers in list syntax, not arbitrary NEON `v` registers.
