# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmls.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmls.s`
This is the main positive MC test matrix for SME2 `fmls`, verifying assembly, disassembly, object round-trip, and unknown-instruction fallback under `-mattr=+sme2,+sme-f64f64`. It covers `za.d` and `za.s` forms across scalar/vector operands, indexed lanes, source vector lists, and `vgx2`/`vgx4` groupings, while also checking canonicalization from shorthand list syntax like `{z0.d-z1.d}` to normalized printed forms. The file integrates directly with AArch64 SME2 encoder/parser tables and is high-risk for drift because the encodings and expected pretty-print strings are manually enumerated at very large scale.
