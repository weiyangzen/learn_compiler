# Research: sources/lttng-tools/src/common/trace-chunk.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/trace-chunk.hpp`
Public API for trace chunk operations. It declares creation, copying, id/timestamp/name accessors, credential setters, owner/user mode transitions, directory/file operations, close-command control, id comparison, and refcount management.
Important concepts documented here are owner vs user chunks, close-command enum values (`MOVE_TO_COMPLETED`, `NO_OPERATION`, `DELETE`), and status reporting via `enum lttng_trace_chunk_status`.
Integration role is the stable internal contract used by sessiond/consumerd/relayd-side code. Study note: comments are essential because many operations are only valid after mode/credential initialization and the API does not enforce sequencing at the type level.
