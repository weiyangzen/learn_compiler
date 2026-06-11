# Research: sources/llvm-project/llvm/test/MC/AArch64/tls-add-shift.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/tls-add-shift.s`
Purpose: verifies TLS `add` relocations print with the implicit `lsl #12` form.
Important symbols/configuration: `#:tprel_hi12:var` and `#:dtprel_hi12:var`.
Dependencies/integration: tests relocation kind selection plus disassembly rendering of shifted add-immediates.
Risks/study notes: only covers high-12 add forms, not the full TLS relocation family.
