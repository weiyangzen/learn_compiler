# Research: sources/lttng-tools/src/bin/lttng/commands/status.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/status.cpp`
- Implements `lttng status` as a compatibility/front-end command that forwards to `cmd_list()` using the current default session and a filtered option set.
- The main symbol is `status()`, which constructs a synthetic `argv` vector containing `list`, the session name, and any domain/display flags. Dependencies are default-session lookup, `cmd_list()`, and `popt`.
- Integration-wise, this command is mostly argument translation rather than independent logic. The main risk is drift: if `list` semantics or accepted flags change, this shim must stay synchronized.
