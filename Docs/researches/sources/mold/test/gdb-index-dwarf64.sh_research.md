# Research: sources/mold/test/gdb-index-dwarf64.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-dwarf64.sh`
Purpose: checks `.gdb_index` support with DWARF64 sections. Important symbols/config: builds both non-indexed `e.so` and indexed `f.so`; probes GDB compatibility, then validates indexed exe runtime and backtrace. Dependencies/integration: handles older GDB false negatives explicitly. Risks/study notes: comments document real compatibility landmines in consumers, not just producer behavior.
