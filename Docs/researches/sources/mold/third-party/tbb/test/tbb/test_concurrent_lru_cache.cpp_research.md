# Research: sources/mold/third-party/tbb/test/tbb/test_concurrent_lru_cache.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_concurrent_lru_cache.cpp`
Purpose: preview-feature smoke tests for `tbb::concurrent_lru_cache` focusing on returned values, unused-object retention, LRU capacity, eviction order, in-use protection, and zero-history behavior. Important symbols: preset fixtures from `common/concurrent_lru_cache_common.h`, especially `preset_default`, `preset_instance_count`, `preset_map_instance_count`, and handle lifetime checks via `preset::handle_type`. Dependencies: preview macro `TBB_PREVIEW_CONCURRENT_LRU_CACHE`, `utils::LifeTrackableObject`, and preset helpers that expose source instance counts and eviction tracking. Integration role: validates the cache’s contract around handle ownership and “unused history” bookkeeping rather than parallel behavior. Risks/study notes: coverage is intentionally narrow and mostly semantic; concurrency edge cases are not exercised here.
