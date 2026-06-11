# Research: sources/mold/test/defsym.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/defsym.sh`
Purpose: tests `-defsym` for absolute values and symbol aliasing in a PIE. Important symbols/config: undefined `foo`, `bar`, `baz`; link assigns `foo=16`, `bar=0x2000`, `baz=print`, then runtime prints their addresses. Dependencies/integration: checks both absolute symbol materialization and function alias binding. Risks/study notes: address formatting is architecture/runtime sensitive but kept simple.
