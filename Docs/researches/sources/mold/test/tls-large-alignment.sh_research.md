# Research: sources/mold/test/tls-large-alignment.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-large-alignment.sh`
Purpose: verifies large TLS alignment (256 bytes) is preserved in executables and DSOs. Important symbols/config: `_Thread_local int x = 42`, `_Alignas(256) _Thread_local int y[]`; main prints `&x % 256` plus contents, expecting `0 42 1 2 3`. Dependencies/integration: TLS alignment across static and shared layouts. Risks/study notes: alignment check uses `x`, not `y`, but still validates block placement outcome.
