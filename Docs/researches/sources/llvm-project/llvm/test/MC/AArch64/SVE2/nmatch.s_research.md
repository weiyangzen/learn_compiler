# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/nmatch.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nmatch.s`
Purpose: positive encode/decode coverage for `nmatch` on byte and halfword forms. It verifies SVE2-only gating and unknown fallback without SVE2. Integration role is binary regression protection for the negative-match predicate instruction. Study note: as with `match.s`, the governing predicate is restricted while destination predicate numbering is not.
