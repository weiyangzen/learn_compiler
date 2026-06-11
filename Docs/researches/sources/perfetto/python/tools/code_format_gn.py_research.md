# Research: sources/perfetto/python/tools/code_format_gn.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_gn.py`
Purpose: formatter wrapper for GN build files.

Important symbols/configuration: `GnFormat` handles `.gn` and `.gni`, runs `tools/gn format`, and supports dry-run mode.

Dependencies/integration: same shared formatter framework as other `code_format_*` modules.

Risks/study notes: requires local `tools/gn`; otherwise exits with guidance.
