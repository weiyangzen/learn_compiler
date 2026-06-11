# Research: sources/mold/test/strip.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/strip.sh`
Purpose: tests full `-strip-all` on a direct mold link. Important symbols/config: assembler object with `_start`, `foo`, `bar`, local `.L.baz`; unstripped output shows symbols, stripped output shows none. Dependencies/integration: symbol-table removal. Risks/study notes: local-label expectations vary on RISC-V/LoongArch and are skipped accordingly.
