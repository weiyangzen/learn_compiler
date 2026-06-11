# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqabs-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqabs-diagnostics.s`
Negative coverage for predicated `sqabs`, with one notable feature interaction: `p0/z` is rejected as requiring `sme2p2 or sve2p2`, while `p8/m` triggers the restricted-predicate diagnostic. This makes the file useful for studying how feature gating and operand validation are ordered in the assembler.
