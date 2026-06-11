# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f32mm.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f32mm.s`
Purpose: positive encode/decode and re-encoding tests for `fmmla z*.s, z*.b, z*.b` under `+sve2,+f8f32mm`. Dependencies include `llvm-mc`, `llvm-objdump`, `FileCheck`, and the extra disassemble pass. Integration role is binary-format stability for the FP8->FP32 matrix multiply extension. Study note: required feature diagnostics say `f8f32mm sve2`, which distinguishes it from the other FMMLA families.
