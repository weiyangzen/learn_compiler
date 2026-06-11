# Research: sources/mold/third-party/tbb/include/oneapi/tbb/enumerable_thread_specific.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/enumerable_thread_specific.h`
- Purpose: public `enumerable_thread_specific` container implementation, backed by lazily-created per-thread/per-suspend-point locals plus enumeration and combination utilities.
- Important symbols: `ets_key_usage_type`, `ets_base`, `ets_key_selector`, `enumerable_thread_specific`, iterators `enumerable_thread_specific_iterator` and `segmented_iterator`, constructors `construct_by_*`, callback polymorphism `callback_base`/`callback_leaf`, `ets_element`, and `flattened2d`.
- Dependencies/integration: builds on detail helpers, `concurrent_vector`, allocators, profiling, OS TLS APIs, and `task.h` for suspend-aware keys. It is a public wrapper exported into `tbb::v1`.
- Configuration: three keying modes are visible: `ets_no_key`, `ets_key_per_instance`, and optionally `ets_suspend_aware`. Windows vs pthread TLS backends are selected per platform.
- ABI/implementation notes: locals live inside a `concurrent_vector<padded<ets_element<T>>>`, so addresses stay stable. Hash-table metadata in `ets_base` tracks key-to-local mappings; `ets_key_per_instance` adds native TLS caching.
- Risks: concurrency and lifetime are nontrivial. `table_lookup` grows lock-free-ish hash arrays with open addressing and root-table replacement. Move operations sometimes implement semantics via swap or elementwise move rather than pure pointer stealing, so studying exception and iterator/address guarantees is important.
