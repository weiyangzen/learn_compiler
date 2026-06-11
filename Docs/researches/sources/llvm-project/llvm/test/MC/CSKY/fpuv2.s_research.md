# Research: sources/llvm-project/llvm/test/MC/CSKY/fpuv2.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/fpuv2.s`
Purpose: validates v2 FPU vector load/store-multiple encodings and register-sequence diagnostics. Important instructions are `fldms/fldmd/fstms/fstmd vr1-vr2, (a1)`; integration is FPU extension encoding, with risk around even/valid register-pair checks.
