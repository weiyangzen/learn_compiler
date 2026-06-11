# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mopa.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mopa.s`
Positive encoding test for FP8 SME2 `fmopa` in half-accumulate (`za*.h`) and single-accumulate (`za*.s`) forms. Important symbols are the two feature gates, `CHECK-INST`/`CHECK-ENCODING`/`CHECK-UNKNOWN`, and the split between `sme-f8f16` and `sme-f8f32` requirements. It integrates the AArch64 MC encoder/decoder for FP8 matrix outer-product instructions; risk is mostly feature-bit drift or canonicalization drift in ZA tile printing.
