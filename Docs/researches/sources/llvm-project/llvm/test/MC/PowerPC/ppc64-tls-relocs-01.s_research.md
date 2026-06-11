# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-01.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-01.s`
Purpose: tests local-exec and initial-exec-style TLS relocation emission for a 4-byte TLS object using many indexed load/store instructions with `@tls`. Important symbol is thread-local `t` in `.tbss`; key relocations are `R_PPC64_TPREL16_HA`, `R_PPC64_TPREL16_LO`, `R_PPC64_GOT_TPREL16_*`, and repeated `R_PPC64_TLS`. Integration role: ensures non-D-form indexed TLS memory ops still attach the generic TLS relocation. Risk/study note: broad instruction coverage makes it useful when changing operand classification for TLS forms.
