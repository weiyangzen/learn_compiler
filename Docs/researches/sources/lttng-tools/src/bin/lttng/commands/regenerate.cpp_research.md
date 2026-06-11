# Research: sources/lttng-tools/src/bin/lttng/commands/regenerate.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/regenerate.cpp`
Purpose: implements `lttng regenerate` command family with `metadata` and `statedump` subcommands.

Important symbols/configuration:
- Options: `--session`, `--list-options`, `--list-commands`.
- Action table contains `regenerate_metadata` and `regenerate_statedump`.
- `handle_command()` dispatches subcommands and wraps MI action serialization.
- `regenerate_metadata()` calls `lttng_regenerate_metadata(session_name)`.
- `regenerate_statedump()` calls `lttng_regenerate_statedump(session_name)`.

Dependencies:
- `popt`, MI writer helpers, default-session helpers from command infra.

Integration role:
- General regeneration command, partly overlapping the dedicated `metadata` command.
- Uses the same subcommand/action-table pattern as `metadata.cpp`.

Risks:
- Functional duplication with `metadata.cpp` can drift.
- Error handling is inconsistent: `regenerate_statedump()` does not print daemon error strings on failure, unlike metadata path.
- Same global-state/manual-MI concerns as sibling command files.

Study notes:
- This appears to be the more general replacement for the older metadata-specific command structure.
- Useful comparison point for style evolution across the codebase.
