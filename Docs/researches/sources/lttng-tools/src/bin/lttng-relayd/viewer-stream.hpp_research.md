# Research: sources/lttng-tools/src/bin/lttng-relayd/viewer-stream.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-stream.hpp`
- Purpose: declares the viewer-side stream state object and its management API.
- Important symbols: `relay_viewer_stream` stores back-reference `stream`, open data/index handles, trace chunk ref, rotation tracking (`last_seen_rotation_count`), cursor state (`current_tracefile_id`, `index_sent_seqcount`), metadata bookkeeping, and hash/RCU nodes.
- Dependencies: `ctf-trace.hpp`, `lttng-viewer-abi.hpp`, `stream.hpp`, URCU/refcount fields, and LTTng hash table node types.
- Integration role: documents the concurrency model: updates are protected by the associated relay stream lock, while teardown/publication can come from either viewer or producer side.
- Risks and study notes: the header comment is the key lifetime contract. Note the API exposes rotation and tail-sync helpers but not file opening directly, which keeps cursor management centralized in the `.cpp`.
