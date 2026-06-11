# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclt-diagnostics.s`
Purpose: negative validation for `sbclt`, mirroring `sbclb-diagnostics.s`. Integration role is semantic coverage for the top-half subtract-with-carry variant. Study note: the only explicit illegal widths are `.b` and `.h`, reinforcing that legal forms start at `.s`.
