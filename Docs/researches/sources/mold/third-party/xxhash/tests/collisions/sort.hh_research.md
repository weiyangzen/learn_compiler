# Research: sources/mold/third-party/xxhash/tests/collisions/sort.hh

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/sort.hh`
Purpose: C-compatible declarations for the C++ sort helpers. Important symbols: `sort64()`, `sort128()`, plus `XXH128_hash_t` exposure through `XXH_STATIC_LINKING_ONLY`. Integration role: lets C code call C++ sorting implementations. Risks/study notes: includes `xxhash.h` from the public header side but requests static-linking-only types.
