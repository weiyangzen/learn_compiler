# Research: sources/lttng-tools/src/common/trace-chunk-registry.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/trace-chunk-registry.hpp`
Declares the trace chunk registry API, which maps `(session_id, chunk_id)` or anonymous session chunks to `lttng_trace_chunk` objects. Key operations are create/destroy, publish, find, existence query, anonymous find, and `put_each_chunk()`.
Important design note: registry does not conceptually own chunks forever; chunks unpublish themselves on last reference release, and callers must be RCU threads. Integration role is coordination of trace chunk identity across sessiond/consumerd/relayd.
Risks: lifecycle is subtle, especially around reference counting and RCU requirements; overloaded `publish_chunk()` semantics differ by whether `previously_published` is requested.
