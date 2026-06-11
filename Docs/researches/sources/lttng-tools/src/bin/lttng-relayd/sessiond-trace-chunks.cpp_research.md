# Research: sources/lttng-tools/src/bin/lttng-relayd/sessiond-trace-chunks.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/sessiond-trace-chunks.cpp`
- Purpose: maintains a relay-local registry of per-sessiond trace chunk registries keyed by `sessiond_uuid`, enabling chunk sharing across multiple relay sessions from the same session daemon.
- Important symbols/config:
  - `sessiond_trace_chunk_registry` owns a `cds_lfht`.
  - `trace_chunk_registry_ht_element` holds key, refcount, RCU node, and embedded `lttng_trace_chunk_registry *`.
  - Main APIs: `session_created`, `session_destroyed`, `publish_chunk`, `get_chunk`, `get_anonymous_chunk`, `chunk_exists`.
- Dependencies:
  - Uses `lttng_trace_chunk_registry_*` APIs heavily.
  - Depends on URCU hash tables/refcounting for concurrent lookup and deferred free.
- Integration role:
  - Sessions notify create/destroy so the relay can retain one chunk registry per originating session daemon.
  - `publish_chunk()` de-duplicates chunks by `(sessiond_uuid, session_id, chunk_id)` and intentionally drops the registry’s own retained reference so relay/session/stream ownership controls chunk lifetime.
- Risks:
  - Registry reference accounting is subtle: session creation acquires/creates, session destruction releases twice on successful `find()` (session-held ref + lookup-acquired ref).
  - Destruction assumes the registry object is created/destroyed by the same thread.
  - Chunk deduplication correctness is critical for multi-domain rotations sharing a directory handle.
- Study notes:
  - The large header comment is accurate and worth treating as the design contract.
  - `sessiond_trace_chunk_registry_publish_chunk()` explains the unusual reference-dropping policy that differs from consumerd.
