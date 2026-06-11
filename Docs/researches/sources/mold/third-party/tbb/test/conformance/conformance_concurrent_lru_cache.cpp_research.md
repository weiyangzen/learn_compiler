# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_lru_cache.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_lru_cache.cpp`
- Purpose: preview-API sanity checks for `concurrent_lru_cache`, focused on construction, handle move behavior, boolean conversion, cache hits, and LRU history sizing.
- Important symbols/config: `#define TBB_PREVIEW_CONCURRENT_LRU_CACHE 1` enables the API; tests use preset fixtures from `common/concurrent_lru_cache_common.h` such as `preset_default`, `preset1`, `preset_call_count`, and `preset_instance_count`.
- Dependencies: `oneapi/tbb/concurrent_lru_cache.h` plus preset/test support from the common helper header.
- Integration role: validates the public handle-based access pattern (`cache[key]` returning a handle) and the basic caching contract that repeated hits do not re-run the value callback.
- Risks/study notes: coverage here is intentionally shallow compared with other container files; it is mainly API smoke coverage for a preview feature, so deeper eviction/concurrency guarantees are not visible in this file.
