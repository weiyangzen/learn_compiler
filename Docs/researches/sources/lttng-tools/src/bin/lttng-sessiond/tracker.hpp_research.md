# Research: sources/lttng-tools/src/bin/lttng-sessiond/tracker.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/tracker.hpp`
Declares the opaque `process_attr_tracker`, status enum, and inclusion-set/policy APIs. Integration role: public surface for session code manipulating process trackers without exposing LFHT internals. Study note: status codes distinguish duplicate/missing/policy errors from generic failure, which is useful when mapping to user-visible CLI errors.
