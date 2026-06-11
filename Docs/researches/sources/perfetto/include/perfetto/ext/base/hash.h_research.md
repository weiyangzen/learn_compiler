# Research: sources/perfetto/include/perfetto/ext/base/hash.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/hash.h`
Purpose: defines Perfetto’s Abseil-style hash customization point via `PerfettoHashValue`. Important symbols: built-in `PerfettoHashValue` overloads for `std::optional`, `std::pair`, `std::tuple`, `std::unique_ptr`, and `std::shared_ptr`; `AlreadyHashed<T>` bypasses rehashing in unordered containers. Integration role: custom user types can opt into the Murmur-based hashing layer by defining a friend `PerfettoHashValue(H, const T&)`. Risk/study: pointer overloads hash addresses via `get()`, so identity rather than pointee contents is hashed.
