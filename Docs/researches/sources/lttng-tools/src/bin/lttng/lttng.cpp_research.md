# Research: sources/lttng-tools/src/bin/lttng/lttng.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/lttng.cpp`
- This is the CLI entry point: it parses top-level options, selects a subcommand, handles global MI/verbosity/sessiond options, and wraps execution in broad exception handling.
- Central symbols are `commands[]`, `handle_command()`, `parse_args()`, `_main()`, and `main()`. Dependencies include getopt, liblttng global option setters, the many `cmd_*` entry points, and optional client self-instrumentation tracepoint loading.
- Integration role is the root dispatcher for the whole `lttng` executable. Study the return-code normalization carefully: command handlers return mixed `CMD_*` values and negative LTTng codes, and `parse_args()` maps them into process exit codes and user messages.
