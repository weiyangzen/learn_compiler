# Research: sources/lttng-tools/src/bin/lttng-relayd/ctf-trace.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/ctf-trace.hpp`
- Purpose: declares the `ctf_trace` object representing one trace subdirectory within a relay session.
- Important symbols: back-reference `session`, relative `path`, unique `id`, RCU-protected `viewer_metadata_stream`, RCU-traversed `stream_list` with `stream_list_lock`, hash-table node `node`, and `metadata_stream_sent_to_viewer` to track live-viewer exposure.
- Dependencies/integration: includes `session.hpp`, `stream.hpp`, `viewer-stream.hpp`, and hashtable/refcount support; lock-order comment states `ctf_trace.lock` nests inside the session lock.
- Risks/study notes: object state is split across mutex protection, RCU traversal, and refcounting; the “metadata stream already sent” flag is central to live-viewer behavior, especially when traces temporarily lack a metadata stream.
