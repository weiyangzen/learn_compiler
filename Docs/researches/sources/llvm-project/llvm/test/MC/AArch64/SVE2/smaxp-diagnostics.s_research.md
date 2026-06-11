# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smaxp-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smaxp-diagnostics.s`
Purpose: negative tests for predicated `smaxp`, enforcing destination/source aliasing, equal widths, `/m` predicate use, and restricted predicate range. Integration role is semantic coverage for signed pairwise max. Study note: this is the integer analogue of the `fmaxp` family, with the same predicate structure.
