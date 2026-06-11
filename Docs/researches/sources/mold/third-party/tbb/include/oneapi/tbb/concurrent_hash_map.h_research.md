# Research: sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_hash_map.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_hash_map.h`
- Purpose: lock-based concurrent hash map with segmented bucket growth, fine-grained accessors, range support, and optional preview mutex customization.
- Important symbols: internal `hash_map_base`, `bucket`, `node`, `bucket_accessor`; public `concurrent_hash_map<Key,T,...>`, `accessor`, `const_accessor`, `range_type`; state markers `rehash_req_flag` and `empty_rehashed_flag`.
- Dependencies: many TBB internals (`spin_rw_mutex`, allocators, hash helpers, range helpers, assertion/utils) plus atomics and STL utilities.
- Integration role: major concurrent associative container in the TBB API; also exercised by the Fibonacci example in this subset.
- Risks: implementation is complex and sensitive to memory ordering, bucket rehash state, and accessor lifetime; `rehash()`/iteration/serial APIs are explicitly not generally concurrent-safe; internal growth and lazy rehashing make debugging harder.
- Study notes: inserts/finds go through a single `lookup` template that handles growth, retries on mask races, and optional accessor locking; accessors pin node mutexes, which is central to safe element-level access.
