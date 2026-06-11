# Research: sources/lttng-ust/src/common/hash.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/hash.h`
- Small helper header for hashing fixed-width machine words and `uint32_t` arrays, based on Bob Jenkins lookup3 mix/final routines.
- Main APIs are `lttng_hash_u32()`, `lttng_hashword2()`, and `lttng_hash_mix()`, with 32-bit vs 64-bit word-size specializations.
- Depends on `urcu/compiler.h` and `CAA_BITS_PER_LONG`; intended for internal hash-table indexing where power-of-two bucket sizing is assumed.
- Risks/study notes: this is non-cryptographic hashing, the 64-bit path hashes pointer-sized data by splitting into two 32-bit words, and misuse of `length` assertions would be a correctness bug.
