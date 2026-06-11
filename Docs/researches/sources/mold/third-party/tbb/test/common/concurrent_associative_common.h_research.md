# Research: sources/mold/third-party/tbb/test/common/concurrent_associative_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concurrent_associative_common.h`
- Purpose: main reusable test harness for concurrent associative containers, covering maps/sets, multi/non-multi variants, ranges, heterogeneous lookup, allocator behavior, node handling, move support, and concurrency.
- Important symbols: `AllowMultimapping`, `ValueFactoryBase`/`Value`, `SpecialMapTests`, `SpecialMultiMapTests`, `test_basic_common`, `test_concurrent_common`, `TypeTester`-style helpers, heterogeneous key fixtures (`int_key`, `char_key`, `hash_with_transparent_key_equal`), and exception/move probes (`CountingKey`, `test_insert_by_generic_pair`, `test_exception_on_copy_ctor`).
- Dependencies/integration: aggregates many local test headers (`custom_allocators`, `container_move_support`, `concepts_common`, `node_handling_support`, `containers_common`, etc.) plus `oneapi/tbb/parallel_for.h`; this is the common backbone for both ordered and unordered concurrent container test suites.
- Risks/study notes: many helpers assume standard container API plus TBB-specific `unsafe_*` and `range()` members. The file mixes API conformance tests with concurrency stress, so failures can come from iterator/category assumptions, allocator propagation, or duplicate-key semantics depending on container specialization.
