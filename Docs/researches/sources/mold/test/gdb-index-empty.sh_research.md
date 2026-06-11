# Research: sources/mold/test/gdb-index-empty.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-empty.sh`
Purpose: ensures `-gdb-index` does not emit an empty `.gdb_index` for objects lacking useful debug info. Important symbols/config: trivial `_start` object, direct mold link, `.gdb_index` must be absent. Dependencies/integration: negative case for index generation. Risks/study notes: avoids useless or malformed empty sections.
