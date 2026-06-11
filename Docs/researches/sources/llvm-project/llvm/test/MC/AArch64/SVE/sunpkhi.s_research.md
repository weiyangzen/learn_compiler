# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpkhi.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpkhi.s`
Positive encode/decode regression for `sunpkhi` on all supported widenings: `z*.h <- z*.b`, `z*.s <- z*.h`, and `z*.d <- z*.s`. It integrates as a compact MC test for sign-unpack-high instructions, with low risk except for exact-byte churn if encoding tables move.
