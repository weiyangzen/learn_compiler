# Research: sources/lttng-tools/src/bin/lttng/utils.hpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/utils.hpp`
- Declares the shared CLI utility surface and the `lttng::cli::session_spec` selector type.
- Key exports are the session lookup helpers, command/option listing, count-order helpers, relayd/session stats helpers, archive-location printing, and `lttng::cli::list_sessions()`.
- Integration role is interface glue between many command translation units. Study note: `session_spec` is the common abstraction enabling `NAME`, glob, and `ALL` behaviors in both `start` and `stop`.
