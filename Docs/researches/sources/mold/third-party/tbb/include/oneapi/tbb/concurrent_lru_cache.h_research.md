# Research: sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_lru_cache.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_lru_cache.h`
- Purpose: preview concurrent LRU cache built around serialized aggregator operations plus lazy value construction.
- Important symbols/configuration: gated by `TBB_PREVIEW_CONCURRENT_LRU_CACHE`; `concurrent_lru_cache<KeyT, ValT, KeyToValFunctorT>`; `handle_object`; storage in `std::map` plus LRU `std::list`; operations `retrieve_aggregator_operation` and `signal_end_of_usage_aggregator_operation`.
- Dependencies: `_aggregator.h`, `_assert.h`, STL `map/list/algorithm`, atomics.
- Integration role: experimental high-level cache container layered on TBB’s aggregator pattern rather than fine-grained locking.
- Risks: whole-cache mutation is serialized through the aggregator, so scalability depends on operation batching; cached value creation occurs outside the aggregator and relies on `my_is_ready` handoff; cache entries are reference-counted manually.
- Study notes: `operator[]` either creates a placeholder and computes the value or waits until another thread finishes; eviction happens only when the last handle is released.
