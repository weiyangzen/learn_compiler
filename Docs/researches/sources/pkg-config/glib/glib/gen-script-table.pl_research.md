# Research: sources/pkg-config/glib/glib/gen-script-table.pl

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gen-script-table.pl`
- Purpose: converts Unicode `Scripts.txt` into a compact `gscripttable.h`.
- Important symbols/config: `G_EASY_SCRIPTS_RANGE` is fixed at `0x2000`; codepoints below that get a dense `g_script_easy_table[]`, while higher ranges go into `g_script_table[]` entries of `{ start, chars, script }`.
- Dependencies/integration: expects exactly one input file, parses header comments to capture source filename, uppercases script names to match `G_UNICODE_SCRIPT_*` enum constants expected elsewhere in GLib.
- Risks: assumes input format stability and enum-name compatibility; no `strict` mode or schema abstraction, so malformed Unicode data hard-fails.
- Study notes: adjacent same-script ranges are merged late, reducing output size; the split “easy table + range table” is an optimization for common low codepoints.
