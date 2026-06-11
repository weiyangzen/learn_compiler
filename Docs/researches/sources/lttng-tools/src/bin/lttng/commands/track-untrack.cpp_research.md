# Research: sources/lttng-tools/src/bin/lttng/commands/track-untrack.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/track-untrack.cpp`
- Implements both `lttng track` and `lttng untrack` over process-attribute trackers for kernel and UST domains, including `pid/vpid/uid/vuid/gid/vgid` and `--all`.
- Important symbols are `process_attr_command_args`, `ust_process_attr_supported()`, `run_command_all()`, `run_command_string()`, `run_command()`, and `cmd_track_untrack()`. Dependencies include tracker handle APIs from liblttng, dynamic pointer arrays, MI serialization, and domain validation utilities.
- Integration role is substantial: it parses multi-tracker requests, rewrites unsupported UST attributes for compatibility, and applies per-value tracker operations. Risks/study notes: mixed numeric/string parsing, stateful tracker policy switching to `INCLUDE_SET`, and MI success emission per value can make partial-failure behavior subtle.
