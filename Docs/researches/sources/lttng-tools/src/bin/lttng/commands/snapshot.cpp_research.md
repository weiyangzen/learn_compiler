# Research: sources/lttng-tools/src/bin/lttng/commands/snapshot.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/snapshot.cpp`
- Implements the multi-action `lttng snapshot` command family: `add-output`, `del-output`, `list-output`, and `record`, with shared option parsing and optional MI emission.
- Important symbols are `create_output_from_args()`, `list_output()`, `add_output()`, `del_output()`, `record()`, `handle_command()`, and the `actions[]` dispatch table. It depends on liblttng snapshot APIs, `utils_parse_size_suffix()`, default-session lookup, and MI writers.
- This file is the CLI adapter between snapshot-related user syntax and snapshot output objects. Study the error normalization in `handle_command()` carefully: subcommands return a mix of `cmd_error_code` and negative `lttng_error_code`, and special cases like `-LTTNG_ERR_SNAPSHOT_NODATA` are intentionally downgraded for user UX.
