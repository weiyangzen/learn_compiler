# Research: sources/lttng-tools/src/bin/lttng-sessiond/snapshot-output.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/snapshot-output.hpp`
Header-only API for creating `snapshot_output` objects either from URL strings or pre-parsed `lttng_uri` arrays. Dependencies are opaque `ltt_session::locked_ref`, `consumer_output`, `snapshot_output`, and `snapshot`, so this is a narrow integration boundary between snapshot orchestration and URI/consumer setup. Study note: the locked session reference suggests downstream initialization may need session context for network consumer configuration.
