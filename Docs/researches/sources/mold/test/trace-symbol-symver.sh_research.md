# Research: sources/mold/test/trace-symbol-symver.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/trace-symbol-symver.sh`
Purpose: checks `--trace-symbol` accepts versioned symbol names. Important symbols/config: shared object exports `foo@VER1`/`VER2`/`VER3`; both library build and executable link trace `'foo@VER1'`. Dependencies/integration: trace facility plus symbol-version lookup. Risks/study notes: runtime success is secondary to trace acceptance.
