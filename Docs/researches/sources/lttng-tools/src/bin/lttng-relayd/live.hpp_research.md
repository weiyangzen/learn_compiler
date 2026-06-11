# Research: sources/lttng-tools/src/bin/lttng-relayd/live.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/live.hpp`
- Purpose: exposes the live-viewer subsystem entry points and the shared `make_viewer_streams()` helper.
- Important symbols: `relayd_live_create()`, `relayd_live_stop()`, `relayd_live_join()`, and `make_viewer_streams(...)`.
- Dependencies/integration: imports `lttng-relayd.hpp` and `common/uri.hpp`; this header is the bridge between main relayd startup/shutdown code and the live subsystem.
- Risks/study notes: `make_viewer_streams()` is part of the public surface of this subsystem, so its lock/refcount preconditions matter beyond `live.cpp` itself.
