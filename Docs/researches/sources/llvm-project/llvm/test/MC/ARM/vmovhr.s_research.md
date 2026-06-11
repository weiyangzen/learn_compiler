# Research: sources/llvm-project/llvm/test/MC/ARM/vmovhr.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vmovhr.s`
Purpose: tests `vmov.f16` transfers between half-precision scalar `s` registers and core registers on Thumbv8.2-A with FP16 enabled, including `sp` acceptance and `pc` rejection. Important mnemonics are directional `vmov.f16 r, s` and `vmov.f16 s, r`. Study note: register-class constraints are asymmetric and explicitly asserted.
