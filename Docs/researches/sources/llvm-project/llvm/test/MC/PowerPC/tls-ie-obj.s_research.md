# Research: sources/llvm-project/llvm/test/MC/PowerPC/tls-ie-obj.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-ie-obj.s`
Purpose: initial-exec TLS object relocation test. Important instructions are `addis/ld` through `a@got@tprel` plus `add ... a@tls`; key relocations are `R_PPC64_GOT_TPREL16_HA`, `R_PPC64_GOT_TPREL16_LO_DS`, and `R_PPC64_TLS`. Integration role: validates IE model sequence lowering in assembler/object writer. Risk/study note: uses `.opd` and a synthetic external variable access pattern similar to codegen output.
