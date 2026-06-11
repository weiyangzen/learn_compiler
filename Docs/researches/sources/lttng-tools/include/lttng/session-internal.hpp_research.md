# Research: sources/lttng-tools/include/lttng/session-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/session-internal.hpp`
Small internal extension payload for session summaries. `lttng_session_extended` adds packed optional creation time, shared-memory override path, and trace format metadata beyond the public `lttng_session` layout. Integration role is ABI management: the public struct reserves an `extended` pointer/union for this sort of out-of-line metadata. Risk is keeping the packed extension format compatible with code that populates/reads it across daemon/client boundaries.
