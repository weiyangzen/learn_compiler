# Research: sources/llvm-project/llvm/test/MC/Mips/elf-tls.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf-tls.s`
TLS relocation test across three TLS access styles. `f1`/`f2` use `%tlsgd(t1/t2)` with `__tls_get_addr`, while `f3` uses `%tlsldm(f3.i)` plus `%dtprel_hi/%dtprel_lo`; checks only require `R_MIPS_TLS_LDM`, `R_MIPS_TLS_DTPREL_HI16`, and `R_MIPS_TLS_DTPREL_LO16`. Integration role is verifying MC emits MIPS TLS relocations from assembler expressions; risk is partial coverage because `%tlsgd` relocations are not explicitly checked.
