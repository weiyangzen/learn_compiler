# Research: sources/mold/test/tls-alignment-multi.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-alignment-multi.sh`
Purpose: tests TLS alignment correctness across main thread and spawned thread for mixed `.tdata` and aligned `.tbss`. Important symbols/config: `_Thread_local int x` and 64-byte-aligned `_Thread_local int y`; `test()` prints address modulo 64 in main and child thread, both must be `0`. Dependencies/integration: runtime TLS layout under dynamic loading/thread creation. Risks/study notes: explicitly targets global-dynamic-like glibc behavior.
