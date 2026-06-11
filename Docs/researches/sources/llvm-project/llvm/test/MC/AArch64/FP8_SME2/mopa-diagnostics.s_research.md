# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mopa-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mopa-diagnostics.s`
Negative parser/semantic coverage for FP8 SME2 `fmopa`, focused on restricted predicates, legal ZA tile indices, and matching source element widths. The only dependency is `llvm-mc` with `+sme-f8f16,+sme-f8f32`, and the exact `FileCheck` strings make diagnostic wording part of the contract. Integration role is early validation of operand-class checks before encoding; study note: `.h` targets accept only `za0.h`/`za1.h` style matrix operands and `p0..p7/m`.
