# Research: sources/llvm-project/llvm/test/MC/AArch64/tls-dtprel64.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/tls-dtprel64.s`
Purpose: verifies `%dtprel(...)` expressions in data emit `R_AARCH64_TLS_DTPREL64` relocations.
Important symbols/configuration: `.tdata` TLS section, symbol `var`, `.debug_info` section with four `.xword %dtprel(...)` references.
Dependencies/integration: covers non-text TLS relocations in debug/progbits data, including addends against symbol and section.
Risks/study notes: useful ABI example that TLS relocs are not limited to instructions.
