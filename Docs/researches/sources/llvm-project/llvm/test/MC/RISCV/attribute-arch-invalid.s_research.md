# Research: sources/llvm-project/llvm/test/MC/RISCV/attribute-arch-invalid.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-arch-invalid.s`
Purpose: negative test for invalid `.attribute arch` strings, specifically experimental extensions lacking explicit version numbers. Important configuration is `.attribute arch, "rv32izicfilp"`; expected diagnostic names `zicfilp`. Integration role: protects architecture-string parser policy. Risk/study note: useful reminder that experimental-extension syntax is stricter than stable extension syntax.
