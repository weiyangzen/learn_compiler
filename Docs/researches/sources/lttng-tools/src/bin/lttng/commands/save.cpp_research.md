# Research: sources/lttng-tools/src/bin/lttng/commands/save.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/save.cpp`
Purpose: implements `lttng save`, exporting one or all session configurations to an optional output path.

Important symbols/configuration:
- Options: `--all`, `--output-path`, `--force`, `--help`, `--list-options`.
- `mi_save_print()` serializes the requested save target/path.
- `cmd_save()` builds `lttng_save_session_attr`, sets session name / overwrite / output URL, invokes `lttng_save_session`, and prints success summaries.

Dependencies:
- Raw LTTng save-session APIs, MI writer, `popt`.

Integration role:
- Administrative counterpart to `load.cpp`; persists daemon session configuration state.

Risks:
- Global option state and manual MI cleanup follow older command patterns.
- Final return rewrites `ret` as `-command_ret` on command failure; caller expectations depend on this sign convention.
- Success messaging distinguishes all combinations of named/all and path/no-path, but MI output still reflects only the requested inputs.

Study notes:
- Structurally mirrors `load.cpp`.
- The wildcard `*` is used in MI to represent “all sessions”, not a literal session name.
