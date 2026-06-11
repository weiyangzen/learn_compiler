# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalb.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalb.s`
Positive regression for `sqdmlalb` direct and indexed encodings, feature-gated to SVE2/SME with unknown decode when disabled. It integrates parser/encoder/decoder behavior and is especially useful for byte-level comparison against non-saturating `smlalb`.
