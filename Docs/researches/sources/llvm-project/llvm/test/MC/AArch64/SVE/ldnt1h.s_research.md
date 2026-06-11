# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1h.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1h.s`
Purpose: positive MC/objdump regression for `ldnt1h` SVE/SME encodings, including canonicalization from plain `z0.h` to `{ z0.h }`. Important cases are base-only, `mul vl` offsets at bounds `[-8, 7]`, and register-offset `[x0, x0, lsl #1]`; integration depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`. Risk/study note: this file is mostly about feature gating (`sve or sme`), alias printing, and keeping halfword address-scale/encoding bits distinct from sibling `ldnt1*` forms.
