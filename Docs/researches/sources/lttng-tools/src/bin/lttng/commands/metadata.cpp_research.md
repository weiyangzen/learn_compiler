# Research: sources/lttng-tools/src/bin/lttng/commands/metadata.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/metadata.cpp`
Purpose: older dedicated `lttng metadata` command wrapper with subcommands; only visible action here is `regenerate`.

Important symbols/configuration:
- Options: `--session`, `--list-options`, `--list-commands`.
- Action table `actions[] = { "regenerate", metadata_regenerate }`.
- `handle_command()` resolves subcommand and wraps MI action element emission.
- `metadata_regenerate()` calls `lttng_regenerate_metadata(session_name)`.

Dependencies:
- `popt`, MI writer helpers, `get_session_name()` from command infrastructure.

Integration role:
- Command-group frontend around metadata-specific operations, distinct from the more general `regenerate` command.

Risks:
- Overlap with `regenerate.cpp` suggests duplicated functionality and maintenance burden.
- Global `writer`/`session_name` state and manual MI open/close handling are easy to desynchronize.
- `count_arguments()` assumes null-terminated argv slices from popt.

Study notes:
- This file looks like a legacy command family kept for compatibility.
- Compare with `regenerate.cpp`; both expose metadata regeneration, but with different command shapes.
