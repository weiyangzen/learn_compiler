# Research: sources/llvm-project/llvm/test/MC/RISCV/Zawrs-valid.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Zawrs-valid.s`
Purpose: verifies acceptance and encoding of the standard `Zawrs` wait-on-reservation-set instructions `wrs.nto` and `wrs.sto`. Important configuration is `-mattr=+zawrs` on RV32 and RV64. Integration role: feature flag and opcode coverage. Risk/study note: this file intentionally checks only assembly/disassembly, not ELF flags; `Ztso.s` uses the same pattern.
