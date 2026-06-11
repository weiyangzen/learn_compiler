# Research: sources/llvm-project/llvm/test/MC/AArch64/win-import-call-optimization.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/win-import-call-optimization.s`
Purpose: verifies emission of Windows `.impcall` metadata for import-call optimization records.
Important symbols/configuration: sections `nc_sect`, `tc_sect`, `.impcall`; callsites `.Limpcall0/.Limpcall1`; imported symbols `__imp_a`, `__imp_b`.
Dependencies/integration: ties together code-section relocations (`PAGEBASE_REL21`, `PAGEOFFSET_12L`) with the special `.impcall` info section payload format.
Risks/study notes: ABI/tooling-specific; consumers of `.impcall` depend on exact layout, not just symbol presence.
