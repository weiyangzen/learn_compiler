# Research: sources/lttng-tools/src/bin/lttng/commands/add_context.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/add_context.cpp`
- Purpose: implements `lttng add-context`, including option parsing, domain selection, context-type decoding, MI output, and the actual `lttng_add_context()` calls.
- Important symbols/configuration: large static `ctx_opts[]` table maps user-visible strings to ABI context ids and perf encodings; `get_context_type()` supports built-in contexts, raw perf specs (`perf:cpu|thread:raw:rNNN:name`), and application contexts (`$app.provider:ctx`); `populate_context()` fills `lttng_event_context`; `cmd_add_context()` handles popt parsing and cleanup.
- Dependencies/integration: uses `popt`, liblttng control APIs, MI writer helpers, linked-list utilities from URCU, and global CLI state such as `lttng_opt_mi`.
- Risks: global/static option variables and global `ctx_type_list`, `handle`, `writer` make this command non-reentrant; parsing logic is strict and string-heavy, with manual allocation/free paths for app contexts and raw perf names; domain selection aborts if internal invariants fail.
- Study notes: the command can add multiple `-t` contexts in one invocation by accumulating a list; hidden backward-compat perf aliases remain accepted but are omitted from help output.
