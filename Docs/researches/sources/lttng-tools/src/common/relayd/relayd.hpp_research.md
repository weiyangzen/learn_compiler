# Research: sources/lttng-tools/src/common/relayd/relayd.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/relayd/relayd.hpp`
- Purpose: declarations for the relayd client operations and the per-stream rotation position payload type.
- Important symbols: `struct relayd_stream_rotation_position` and all public `relayd_*` function prototypes.
- Dependencies: relayd/sessiond communication headers, trace chunk support, `lttng/session-descriptor.h`.
- Integration role: shared interface used by code that needs to talk to relayd without including the large implementation file.
- Risks/study notes: the API exposes several protocol-era concepts directly (`stream_id`, `chunk_id`, `trace_format`), so callers are tightly coupled to relayd wire semantics.
