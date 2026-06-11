# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1d-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1d-diagnostics.s`
Negative parser test for non-temporal doubleword structured loads `ldnt1d`. It checks vector-list shape, PN counter restrictions, `/z` predication, and immediate multiples/range.

Integration role: operand-validation coverage for the non-temporal dword load variant. Study note: this is a grammar twin of `ld1d-diagnostics.s`.
