# Research: sources/llvm-project/llvm/test/MC/ARM/fp-armv8-m.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fp-armv8-m.s`
Purpose: large positive coverage for ARMv8.1-M FP/MVE scalar FP opcodes, especially ARMv8 FP extensions reused in M-profile. Important configuration is `thumbv8.1m.main` with either `+mve.fp,+fp64` or `+fp-armv8,+fp64`; symbols are instruction families `vcvt{b,t}`, `vcvt{a,n,p,m}`, `vsel*`, `vmaxnm`/`vminnm`, `vrint*`, and `vmrs ... mvfr2`. Integration role is encoding validation and predicate handling under IT blocks; risk is sheer breadth, since failures can come from parser acceptance, feature gating, or encoding bits.
