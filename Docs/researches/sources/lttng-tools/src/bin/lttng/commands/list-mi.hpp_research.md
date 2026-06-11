# Research: sources/lttng-tools/src/bin/lttng/commands/list-mi.hpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-mi.hpp`
Purpose: declaration for the machine-interface `list` backend.

Important symbols/configuration:
- `void list_mi(const list_cmd_config& config);`

Dependencies:
- Includes `list-common.hpp`.

Integration role:
- Included by `list.cpp` for MI dispatch.

Risks:
- None beyond backend contract drift with `list_cmd_config`.

Study notes:
- Pairs directly with `list-human.hpp`; `list.cpp` chooses between them.
