# Research: sources/lttng-tools/include/lttng/action/path-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/path-internal.hpp`
Internal serialization/copy helpers for `lttng_action_path`, which stores an index vector describing how to descend action lists to reach a target action. Key functions are copy, payload create, and serialize. This is binary-protocol relevant because action paths are transmitted as serialized index arrays.
