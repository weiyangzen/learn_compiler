# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/directives-negative.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/directives-negative.s`
Negative assembler-state test ensuring `.arch_extension nosme`, `.arch ... +nosme`, and related disable directives truly revoke access to `sme`, `sme-f64f64`, and `sme-i16i64` instructions. The probe instructions are `zero {za}`, FP64 `fmopa`, and `addha za0.d`. Integration role is feature-state invalidation across multiple SME subextensions.
