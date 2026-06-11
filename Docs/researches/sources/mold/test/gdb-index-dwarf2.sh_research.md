# Research: sources/mold/test/gdb-index-dwarf2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-dwarf2.sh`
Purpose: checks `.gdb_index` generation/consumption for DWARF v2. Important symbols/config: `greet -> hello -> hello2 -> trap`; both DSO and exe must contain `.gdb_index`, runtime prints hello, GDB backtrace must show all frames. Dependencies/integration: debugger-facing regression for older DWARF. Risks/study notes: same pattern repeats for DWARF3/4 with version-specific coverage.
