# Research: sources/perfetto/src/trace_processor/containers/string_pool.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/string_pool.h`
- Declares the main string interning facility, its compact `Id` encoding, iterator, optional locking, and hot-path lookup API.
- Important symbols: `StringPool::Id` bit layout, `InternString`, `GetId`, `Get`, `SmallStringIterator`, `MaxSmallStringId`, `MaybeLockGuard`.
- Dependencies: Perfetto hash/flat-hash-map/string-view/thread-annotation utilities, `NullTermStringView`.
- Integration role: ubiquitous shared string table for trace processor storage and query layers.
- Risks/study notes: `string_index_` keys only on pre-hashed string content and then debug-checks equality, so collision correctness depends on `FlatHashMap`’s already-hashed key semantics, not stored original strings; `Get` is performance-critical and intentionally avoids locks for small strings.
