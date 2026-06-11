# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullb.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullb.s`
Positive encoding test for `sqdmullb` direct and indexed forms, with SVE2/SME gating and non-SVE2 unknown disassembly. It anchors bytes for the saturating widening multiply bottom-half family and is useful for comparison against `smullb` and `sqdmlalb`.
