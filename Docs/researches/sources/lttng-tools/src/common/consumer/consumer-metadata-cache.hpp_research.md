# Research: sources/lttng-tools/src/common/consumer/consumer-metadata-cache.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-metadata-cache.hpp`
- Purpose: declares the metadata cache data structure and the small API for writing, allocating, destroying, and waiting on metadata flush completion.
- Important symbols/configuration: `consumer_metadata_cache` stores `version`, contiguous `contents`, and a `pthread_mutex_t lock`; `consumer_metadata_cache_write_status` describes caller-visible cache state transitions.
- Dependencies: depends on `consumer.hpp` for channel/stream types and `dynamic-buffer.hpp` for storage.
- Integration role: this header exposes the cache contract used by UST metadata synchronization and channel teardown paths.
- Risks: concurrency guarantees are comment-only; callers must obey locking discipline manually.
- Study notes: the enum documentation is useful because the cache API is semantic, not just read/write bytes.
