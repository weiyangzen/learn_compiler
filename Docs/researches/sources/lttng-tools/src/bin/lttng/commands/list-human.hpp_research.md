# Research: sources/lttng-tools/src/bin/lttng/commands/list-human.hpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-human.hpp`
Purpose: declaration point for the human-readable `list` backend.

Important symbols/configuration:
- `void list_human(const list_cmd_config& config);`

Dependencies:
- Includes `list-common.hpp` for `list_cmd_config`.

Integration role:
- Used by `list.cpp` to dispatch non-MI, non-legacy `list` output.

Risks:
- Minimal; interface stability depends entirely on `list_cmd_config`.

Study notes:
- This header marks `list-human.cpp` as a backend module rather than a standalone command parser.
