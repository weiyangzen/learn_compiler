# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllb-diagnostics.s`
Negative test for `sshllb`, covering per-width immediate ranges starting at zero (`0..7/15/31`), invalid widening width combinations, and `movprfx` incompatibility. This file is useful because widening-left-shift instructions use zero-inclusive immediates, unlike the narrowing-right-shift families.
