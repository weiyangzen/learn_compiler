# Research: sources/llvm-project/llvm/test/MC/PowerPC/tls-gd-obj.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-gd-obj.s`
Purpose: verifies general-dynamic TLS relocation generation in integrated assembly for ELFv1-style PPC64 with `.opd`. Important symbols are `main`, `.L.main`, TLS object `a`, and `__tls_get_addr`; key relocations are `R_PPC64_GOT_TLSGD16_HA`, `R_PPC64_GOT_TLSGD16_LO`, `R_PPC64_TLSGD`, and `R_PPC64_REL24`. Integration role: end-to-end object relocation test for GD model call sequence. Risk/study note: combines `.opd` ABI details with TLS, so failures may come from either layer.
