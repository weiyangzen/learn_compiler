# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlsl-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlsl-diagnostics.s`
Negative validation for `bfmlsl` under `+sme2`. The file codifies rules for `za.s[wX, immf:imml]` selection syntax, including the paired-range form, vector-list size/alignment, restricted indexed source registers (`z0.h..z15.h`), `w8..w11` select registers, `.s` matrix suffix, and lane range `[0,7]`. Its integration role is to freeze parser diagnostics for the “long subtract/accumulate” variant. Main risk is that the long-form `immf:imml` diagnostic text is very specific and can break on parser refactors.
