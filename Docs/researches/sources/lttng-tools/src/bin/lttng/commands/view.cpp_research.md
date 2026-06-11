# Research: sources/lttng-tools/src/bin/lttng/commands/view.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/view.cpp`
- Implements `lttng view`, resolving either a session-backed trace path or a user-provided path, then delegating to `spawn_viewer()`.
- Important symbols are `build_live_path()`, `view_trace()`, and `cmd_view()`. Dependencies are session enumeration via liblttng, hostname lookup, the viewer spawner in `common/spawn-viewer.hpp`, and basic UID/GID checks.
- Integration role is a launcher around trace consumption rather than trace control. Risks include live/non-live branching based on `live_timer_interval`, dependence on session daemon state for session-backed paths, and intentionally disabled MI support.
