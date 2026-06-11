# Research: sources/lttng-tools/src/bin/lttng-sessiond/session.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/session.cpp`

Purpose: central session object lifecycle, lookup, locking/refcounting, trace chunk management, rotation-state reset, and pending memory reclaim bookkeeping.

Important symbols/configuration:
- Global registries:
  - `ltt_sessions_ht_by_id`
  - `ltt_sessions_ht_by_name`
  - `the_session_list`
- Lookup helpers:
  - `session_find_by_name()`
  - `session_find_by_id()`
  - `sample_session_id_by_name()`
- Session list/hash-table maintenance:
  - `add_session_list()`, `del_session_list()`
  - `add_session_ht()`, `del_session_ht()`
- Lock/ref wrappers:
  - `session_lock/unlock`, `session_get/put`
  - `ltt_session::{find_locked_session, find_session, ...}`
- `session_create()`:
  - allocates session,
  - initializes lock/refcount/notifier arrays,
  - creates default local consumer output,
  - validates or auto-generates name,
  - initializes snapshot and rotation state,
  - publishes in list and hash tables.
- `session_release()`:
  - destroys orchestrators/relayd outputs,
  - removes published session from list/hash tables,
  - temporarily tombstones refcount to run destruction notifiers via locked refs,
  - frees consumer, arrays, trigger, paths, object.
- Trace chunk handling:
  - `session_create_new_trace_chunk()`
  - `session_set_trace_chunk()` / `_session_set_trace_chunk_no_lock_check()`
  - `session_close_trace_chunk()`
- Rotation helpers:
  - `session_get_trace_archive_location()`
  - `session_reset_rotation_state()`
- Pending reclaim bookkeeping:
  - `has_pending_recording_channel_memory_reclamation()`
  - `add_pending_reclamation()`
  - `remove_pending_reclamation()`

Dependencies:
- Kernel/UST orchestrators, consumer socket APIs, trace chunk APIs, snapshot/timer helpers, pending-memory-reclamation registry consumer.
- `common/urcu.hpp` for safe iteration.

Integration role:
- Core ownership nexus for almost every higher-level sessiond subsystem.

Risks:
- Session destruction ordering is delicate: removal from name HT happens at `session_destroy()`, removal from id HT happens on final ref release.
- `_session_set_trace_chunk_no_lock_check()` performs multi-peer trace chunk creation; partial failures require careful ref rollback.
- `session_release()` manually rewrites `ref_count.refcount` to a tombstone value before notifier dispatch; this is subtle and correctness-critical.
- `sample_session_id_by_name()` reads the name hash table under RCU but without the session list lock; that is deliberate sampling semantics, not a stable reference.

Study notes:
- This file is the best source for session lifetime rules.
- Read `session_destroy()` and `session_release()` together; visible-vs-owned lifetime is intentionally split.
