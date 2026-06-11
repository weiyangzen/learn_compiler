# Research: sources/llvm-project/llvm/test/MC/CSKY/tls_gd.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/tls_gd.s`
Purpose: validates the TLS global-dynamic code sequence. Important symbols are `xxx@TLSGD32`, `__tls_get_addr@PLT`, and `.LTLS0`; integration is relocation emission for the GD model, with risk around addend conventions (`xxx+0x10`) tied to literal-pool placement.
