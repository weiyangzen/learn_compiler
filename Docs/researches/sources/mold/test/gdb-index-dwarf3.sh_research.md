# Research: sources/mold/test/gdb-index-dwarf3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-dwarf3.sh`
Purpose: same as the DWARF2 test for DWARF v3. Important symbols/config: identical call chain and GDB frame expectations, but compiled with `-gdwarf-3`. Dependencies/integration: ensures version-specific DIE/pubname parsing still feeds `.gdb_index` correctly. Risks/study notes: useful for locating regressions to specific DWARF readers.
