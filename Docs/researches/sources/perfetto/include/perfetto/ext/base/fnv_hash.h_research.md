# Research: sources/perfetto/include/perfetto/ext/base/fnv_hash.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/fnv_hash.h`
Purpose: header-only 64-bit FNV-1a hashing utilities for lightweight, non-cryptographic hashing. Important symbols: `FnvHasher` supports incremental `Update`, variadic `UpdateAll`, `Combine`, and `CreatePartial`; `FnvHash<T>` routes arithmetic types through FNV instead of `std::hash` to avoid poor integer distribution in open-addressing tables. Dependencies/integration: uses STL type traits and also recognizes Perfetto string-like types exposing `kHashable`, `data`, and `size`. Risks/study: arithmetic `Update(T)` hashes raw object bytes, so results depend on in-memory representation and are not a stable cross-ABI serialization hash.
