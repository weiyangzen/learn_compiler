# Research: sources/mold/test/gnu-hash.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gnu-hash.sh`
Purpose: minimal smoke test for `-hash-style=gnu` shared library linking. Important symbols/config: shared object built from `foo`/`bar`/static `baz`; no explicit post-checks beyond successful link. Dependencies/integration: probably guards linker crash/acceptance path. Risks/study notes: weak assertion compared with `hash-style.sh`.
