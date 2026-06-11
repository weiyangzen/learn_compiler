# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/faminmax.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/faminmax.s`
Positive encode/decode coverage for `famin` and `famax` across `.h/.s/.d` forms, with explicit `movprfx`-compatible sequences. Important config is `+faminmax` combined with either `+sve2` or `+sme2`, and the tests verify both feature gating and exact encodings. Integration role is MC regression for new arithmetic opcodes plus movprfx sequencing rules; study note: `p?/m` is canonical here, not `p?/z`.
