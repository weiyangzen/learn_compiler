# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_hash_map.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_hash_map.cpp`
- Purpose: major conformance suite for `concurrent_hash_map`, covering type aliases, insertion/find/erase, iterators/ranges, rehash, copy/assignment/move, exception safety, allocator traits, CTAD, comparisons, and heterogeneous lookup/insert/erase.
- Important symbols/config: custom `MyKey`, `MyData`, `MyHashCompare`, `YourHashCompare`, counting allocators, and `MyDataCount`/`MyDataCountLimit` let the test observe interface use, allocation behavior, and failure cleanup precisely; helpers such as `FillTable`, `CheckTable`, `TestInsertFindErase`, and `TestConcurrency` drive most scenarios.
- Dependencies: `oneapi/tbb/concurrent_hash_map.h`, `parallel_for`, `global_control`, and an extensive common test layer for move support, initializer lists, comparisons, allocators, and state tracking.
- Integration role: serves as the central semantic test for TBB’s lock-partitioned hash table, including accessor-based synchronization, bucket/range traversal, and transparent heterogeneous operations.
- Risks/study notes: several tests are specifically hunting concurrency bugs: same-key races, deadlock-prone same-chain insertion (`InnerInsert`), misuse of accessor constness (`FakeExclusive`), and strong-guarantee behavior during allocator/element-construction failures. The heterogeneous-key block is especially useful for understanding transparent lookup guarantees without temporary key construction.
