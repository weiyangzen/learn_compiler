# Research: sources/lttng-tools/src/bin/lttng-relayd/viewer-stream.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-stream.cpp`
- Purpose: manages `relay_viewer_stream` lifetime, publication, file/index attachment, and tracefile rotation for relayd live viewers.
- Important symbols: `viewer_stream_create()` initializes seek position, duplicates path/channel names, opens index/data files from a `lttng_trace_chunk`, publishes into `viewer_streams_ht`, and special-cases metadata streams via `trace->viewer_metadata_stream`; `viewer_stream_rotate()` advances or resynchronizes `current_tracefile_id`/`index_sent_seqcount`; `viewer_stream_get_by_id()` and `viewer_stream_put()` implement RCU/refcount lookup.
- Dependencies: relay stream locking (`ASSERT_LOCKED(stream->lock)`), URCU (`urcu_ref`, `call_rcu`, read lock guard), relay hash table helpers, trace chunk/index/file helpers, and tracefile array sequencing APIs.
- Integration role: this is the relayd-side state bridge between a producer-side `relay_stream` and a viewer connection’s read cursor over index/data files, including rotation and overwrite catch-up behavior.
- Risks and study notes: publication/teardown is subtle because metadata streams are globally reachable through both the hash table and `viewer_metadata_stream`; error paths deliberately avoid `put` because the object is assumed unpublished. Rotation logic assumes overwrite semantics can force cursor resync to tail, so sequence counters are the key state to trace when debugging missing packets.
