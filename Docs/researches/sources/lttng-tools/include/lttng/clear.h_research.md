# Research: sources/lttng-tools/include/lttng/clear.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/clear.h`
Public API to initiate recording-session clearing via `lttng_clear_session()`, returning a `lttng_clear_handle`. The documentation spells out mode-specific semantics for local/network/snapshot/live sessions and names notable relay/consumer failure codes. Study note: clearing guarantees are semantic, not instantaneous, which is why the async handle exists.
