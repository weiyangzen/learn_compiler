# Research: sources/mold/src/tls.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/tls.cc`
Architecture-specific TLS address helpers. `get_tp_addr` and `get_dtp_addr` compute the link-time model for thread pointer and dynamic thread pointer placement from a `PT_TLS` program header, with per-ISA biases for x86/SPARC/s390x, ARM/SH4, PPC/m68k, RISC-V, and LoongArch. These helpers feed TLS relaxation and synthetic symbol fixing; risk is pure ABI correctness, since a wrong bias silently breaks runtime TLS access.
