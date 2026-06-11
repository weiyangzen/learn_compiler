# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqneg-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqneg-diagnostics.s`
Negative predicated `sqneg` test mirroring `sqabs-diagnostics.s`: `p0/z` currently fails via missing `sme2p2 or sve2p2`, `p8/m` fails restricted-predicate validation, and mismatched element widths are rejected. This is mainly a feature-gating and predicate-class regression.
