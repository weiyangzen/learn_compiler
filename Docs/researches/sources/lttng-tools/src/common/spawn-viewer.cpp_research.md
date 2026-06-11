# Research: sources/lttng-tools/src/common/spawn-viewer.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/spawn-viewer.cpp`
Implements `spawn_viewer()`, which chooses and `execvp()`s a trace viewer. Default selection prefers Babeltrace 2, falls back to Babeltrace 1 on `ENOENT`, and supports a user-provided viewer string split on spaces.
Important helpers are `parse_viewer_option()`, `alloc_argv_from_user_opts()`, and `alloc_argv_from_local_opts()`. Dependencies include build-time config paths `CONFIG_BABELTRACE_BIN` and `CONFIG_BABELTRACE2_BIN`.
Integration role is a CLI/runtime convenience layer for opening traces after recording. Risks: user-option parsing is simple space tokenization with no shell quoting support, `execvp()` replaces the process on success, and live-mode argument synthesis is hardcoded to `-i lttng-live`.
