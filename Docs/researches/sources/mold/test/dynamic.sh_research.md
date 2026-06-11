# Research: sources/mold/test/dynamic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic.sh`
Purpose: smoke test for ordinary dynamic executable layout. Important symbols/config: assembler `main`; resulting executable must DT_NEEDED `libc` and have unresolved dynamic `__libc_start*`. Dependencies/integration: inspects dynamic symbol table with `--use-dynamic`. Risks/study notes: minimal link proving dynamic startup wiring.
