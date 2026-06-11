# Research: sources/mold/third-party/tbb/test/common/concurrent_lru_cache_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concurrent_lru_cache_common.h`
- Purpose: compact helper/preset layer for testing `tbb::concurrent_lru_cache`.
- Important symbols: helper utilities `call_counter`, `cloner`, `map_searcher`, `array_searcher`, and `instance_counter`; preset families `preset_default`, `preset1`, `preset_call_count`, `preset_instance_count`, and `preset_map_instance_count`.
- Dependencies/integration: includes local `test.h`/`utils.h` and `<tbb/concurrent_lru_cache.h>`; presets package a cache instance plus callback/value-source setup so individual tests can focus on eviction and handle semantics.
- Risks/study notes: `instance_counter` tracks shared instance ownership via heap-held counters, so tests can observe cache copies/evictions indirectly. `preset_map_instance_count::is_evicted()` assumes the backing map retains the canonical object and equates “one remaining instance” with eviction from cache history.
