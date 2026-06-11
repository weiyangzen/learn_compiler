# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-float-01.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-float-01.s`
Purpose: same as the previous file but for 4-byte float accesses with `lfsx`/`stfsx`. Important symbol is `myFloat` in `.tbss`. Integration role: complements the integer and double TLS relocation tests to cover scalar FP width variants. Risk/study note: small but useful to catch opcode-class-specific relocation acceptance bugs.
