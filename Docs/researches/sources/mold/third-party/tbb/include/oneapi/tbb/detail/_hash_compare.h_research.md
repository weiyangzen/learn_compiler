# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_hash_compare.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_hash_compare.h`
- Purpose: hash/equality adapter layer used by TBB hash-based containers, plus optional fallback `std::hash` specializations.
- Important symbols: `d1::hash_compare<Key, Hash, KeyEqual>`, `d1::tbb_hash_compare<Key>`, and the C++20 `d0::hash_compare` concept.
- Dependencies/integration: depends on `_containers_helpers.h` for `has_transparent_key_equal`; integrates with concurrent hash containers by normalizing hash/equality APIs and enabling transparent lookup when supported.
- Configuration: `__TBB_CPP20_CONCEPTS_PRESENT` adds the concept; `TBB_DEFINE_STD_HASH_SPECIALIZATIONS` controls `std::hash<std::pair<...>>` and, on some standard libraries, `std::hash<std::basic_string<...>>`.
- Risks/study notes: the adapter exposes both unary hash and binary equality through `operator()`, so overload resolution matters. The optional `std` specializations can affect ODR/portability expectations across toolchains.
