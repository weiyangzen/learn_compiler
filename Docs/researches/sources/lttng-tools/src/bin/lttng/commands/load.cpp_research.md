# Research: sources/lttng-tools/src/bin/lttng/commands/load.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/load.cpp`
Purpose: implements `lttng load`, restoring saved session configurations from disk with optional overrides and MI output.

Important symbols/configuration:
- Global option state: `--input-path`, `--override-url`, `--override-name`, `--force`, `--all`.
- `mi_load_print()` serializes the requested load operation, including overrides.
- `cmd_load()` checks for session daemon availability, resolves session target vs `--all`, creates `lttng_load_session_attr`, canonicalizes input path with `realpath`, applies overrides, and calls `lttng_load_session()`.

Dependencies:
- Raw LTTng load-session APIs, MI writer helpers, session config helper `config_init()`.

Integration role:
- Administrative command for importing saved sessions; updates default session on successful named load.

Risks:
- File-global option variables persist across calls in-process.
- `realpath()` is only applied to `--input-path`; API comment notes absolute paths are required, so user experience depends on this normalization.
- MI output reports requested operation, not post-load discovered session state.

Study notes:
- This command is mostly thin plumbing around `lttng_load_session_attr_*`.
- `--override-name` and `--all` are explicitly incompatible.
