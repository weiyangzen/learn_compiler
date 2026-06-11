# Research: sources/lttng-tools/src/common/consumer/consumer-metadata-cache.cpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-metadata-cache.cpp`
- Purpose: manages an in-memory metadata cache for consumer channels, including versioned writes, reset-on-regeneration behavior, allocation/destruction, and waiting for cache contents to be flushed to the metadata stream.
- Important symbols/configuration: `metadata_cache_update_version()` distinguishes same/new/older versions; `consumer_metadata_cache_write()` returns `APPENDED_CONTENT`, `INVALIDATED`, or `NO_CHANGE`; `consumer_wait_metadata_cache_flushed()` blocks on `metadata_consumed_wait_queue`.
- Dependencies: relies on `lttng_dynamic_buffer`, channel/stream locks, `DEFAULT_METADATA_CACHE_SIZE`, and UST/kernel metadata consumption state exposed through `lttng_consumer_channel` / `lttng_consumer_stream`.
- Integration role: decouples metadata acquisition from metadata stream consumption so sessiond/consumer synchronization can tolerate fragmented or overlapping metadata updates while preserving version boundaries.
- Risks: write semantics assume overlapping writes are logically identical; there is no content verification on overwrite paths, so silent inconsistencies would not be detected here.
- Study notes: the lock ordering is explicit in comments: metadata cache lock nests inside consumer/channel state; understand `consumer_metadata_cache_is_flushed()` before reasoning about metadata wait behavior.
