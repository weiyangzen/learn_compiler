# Research: sources/lttng-tools/src/bin/lttng/commands/set_session.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/set_session.cpp`
- Implements `lttng set-session`: validates a session name, confirms it exists via `lttng_list_sessions()`, then persists it through `config_init()` so later commands can use it as the implicit default.
- Key symbols are `set_session()`, `cmd_set_session()`, and `mi_print()`. Dependencies are the CLI framework in `command.hpp`, config helpers, liblttng session enumeration, and MI XML helpers in `common/mi-lttng.hpp`.
- Integration role is small but central: it updates the CLI-side default-session state consumed by `get_session_name()` in other commands. Risk points are the global `writer`, the full session-list scan for membership, and the fact that success depends on both control-plane state and writable config storage.
