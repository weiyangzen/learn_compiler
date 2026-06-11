# Research: sources/lttng-modules/src/lttng-metadata-print.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-metadata-print.c`
Purpose: append-only writer utilities for the per-session metadata cache.

Important symbols/configuration: `lttng_metadata_begin/end()` implement producer nesting using `metadata_cache->producing`; `lttng_metadata_print_len()` grows the `vzalloc`d cache on demand; `lttng_metadata_vprintf/printf()` are formatting helpers.

Dependencies: session metadata cache structure, mutex/atomic synchronization, `vzalloc/vfree`, and wait queues on `metadata_stream`.

Integration role: common write primitive used by CTF metadata generators and the JSON metadata generator. It also wakes blocked metadata readers when the outermost producer finishes.

Risks: callers must already be inside a metadata production region and usually under `sessions_mutex`; reallocation invalidates previous data pointers, so readers rely on the cache mutex for safety.

Study notes: production is transaction-like: nested producers share the same lock, and wakeups only happen when the outermost call completes.
