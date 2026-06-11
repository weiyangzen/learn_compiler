# Research: sources/llvm-project/llvm/test/MC/CSKY/tls_ld.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/tls_ld.s`
Purpose: validates the TLS local-dynamic sequence combining `@TLSLDM32`, `__tls_get_addr@PLT`, and `@TLSLDO32`. Integration is LD-model lowering, with risk around mixing model-specific relocations in one sequence.
