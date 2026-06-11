# Research: sources/mold/test/gdb-index-dwarf4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-dwarf4.sh`
Purpose: same `.gdb_index` regression for DWARF v4. Important symbols/config: uses `-gdwarf-4` and compressed main object (`-gz`) before final link. Dependencies/integration: validates current mainstream DWARF path. Risks/study notes: likely the most representative everyday configuration of the v2/v3/v4 trio.
