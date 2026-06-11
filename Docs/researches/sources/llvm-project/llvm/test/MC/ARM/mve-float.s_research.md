# Research: sources/llvm-project/llvm/test/MC/ARM/mve-float.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-float.s`
Purpose: extensive MVE floating-point coverage plus negative cases when `mve.fp` is absent. Important symbols span vector/scalar `vrint*`, `vmul`, `vcmla`, `vfma/vfms`, `vadd`, `vcadd`, `vabd`, many `vcvt*` forms, `vneg/vabs`, `vmaxnma/vminnma`, and IT/VPT-predicated variants. Integration role is MVE FP parser/encoder/feature gating; study note: the interleaved `CHECK-NOFP-NOT` assertions make this file sensitive to accidental instruction leakage into integer-only MVE.
