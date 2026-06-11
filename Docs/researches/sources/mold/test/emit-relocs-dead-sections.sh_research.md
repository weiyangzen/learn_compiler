# Research: sources/mold/test/emit-relocs-dead-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/emit-relocs-dead-sections.sh`
Purpose: regression for `-emit-relocs` when dead C++ constructor sections exist. Important symbols/config: two similar objects with globals `x`/`y`, one `main`; runtime checks only one “Hello world” path. Dependencies/integration: tests coexistence of reloc emission with section liveness/debug info. Risks/study notes: less explicit than other tests; likely guarding prior crash/corruption.
