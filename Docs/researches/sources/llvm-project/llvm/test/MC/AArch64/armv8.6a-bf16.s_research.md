# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-bf16.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-bf16.s`
Positive and gating coverage for BF16 SIMD/scalar instructions: `bfdot`, indexed `bfdot`, `bfmmla`, `bfcvtn/bfcvtn2`, scalar `bfcvt`, and `bfmlalb/bfmlalt` with vector and indexed forms. It verifies both raw encodings and exact missing-feature diagnostics. Study note: this file mixes printer normalization and lane-index legality assumptions, so it is broad FEAT_BF16 coverage rather than a single-instruction test.
