# Research: sources/mold/test/arch-x86_64-apx-tlsdesc.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-apx-tlsdesc.sh`
APX TLSDESC regression across relaxed/non-relaxed executable and DSO cases. Assembler uses `%r16` for the descriptor sequence; runtime must still produce `42`, covering new relocation encodings plus TLS descriptor support.
