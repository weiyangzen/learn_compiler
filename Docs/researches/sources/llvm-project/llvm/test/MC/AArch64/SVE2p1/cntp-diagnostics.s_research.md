# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/cntp-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/cntp-diagnostics.s`
Negative test for `cntp` using predicate-as-counter registers `pn*`. It checks invalid pattern operands (`vlx1` rejected here), missing PN suffix, and invalid 32-bit destination register type.

Integration role: parser validation for a new SVE2p1/SME2 counter instruction. Study note: PN registers behave differently from ordinary `p` predicates and require suffixes.
