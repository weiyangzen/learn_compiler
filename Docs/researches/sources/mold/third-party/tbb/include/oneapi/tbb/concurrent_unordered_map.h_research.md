# Research: sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_unordered_map.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_unordered_map.h`
- Purpose: unordered concurrent map/multimap wrappers over `concurrent_unordered_base`.
- Important symbols: `concurrent_unordered_map_traits`, `concurrent_unordered_map`, `concurrent_unordered_multimap`; conveniences `operator[]`, `at`, forwarding `insert`, and cross-variant `merge`.
- Dependencies: `detail/_concurrent_unordered_base.h`, `tbb_allocator.h`, `<functional>`.
- Integration role: hash-based public concurrent associative container with a standard unordered-map-like facade.
- Risks: `at` throws different exception ids for const vs non-const overloads (`invalid_key` vs `out_of_range`) as written here; actual concurrency guarantees and bucket behavior depend on the hidden base.
- Study notes: deduction guides are extensive because constructor overload sets are ambiguous with bucket-count/hash/equality/allocator parameters; the visible layer mainly adapts standard container ergonomics onto the generic base.
