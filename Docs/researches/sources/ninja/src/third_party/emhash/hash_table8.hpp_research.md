# Research: sources/ninja/src/third_party/emhash/hash_table8.hpp

## Purpose
This third-party header provides `emhash8::HashMap`, a compact, high-performance associative container for C++14/17. It is intended as a faster hash-map alternative with contiguous value storage and a separate index table.

## Important APIs/data structures
The main type is `template<class KeyT, class ValueT, class HashT, class EqT, class Allocator, class Policy> class HashMap`. Public APIs mirror much of `std::unordered_map`: iterators, constructors, assignment, `begin/end`, `size`, `empty`, `bucket_count`, `load_factor`, `max_load_factor`, `find`, `contains`, `count`, `try_get`, `try_set`, `insert`, `insert_unique`, `emplace`, `try_emplace`, `insert_or_assign`, `operator[]`, `erase`, `erase_if`, `clear`, `reserve`, `rehash`, `merge`, and comparison operators. Internal storage uses `_pairs` for contiguous `std::pair<KeyT, ValueT>` values and `_index` entries containing `next` and `slot`.

## Control flow
Insertions call `check_expand_need`, hash the key, and use `find_or_allocate` or `find_unique_bucket` to either reuse an existing bucket or locate an empty bucket. Collisions are represented as linked buckets through `_index[].next`; if an occupant is not in its main hash bucket, `kickout_bucket` relocates it. Lookups compute the main bucket and walk the collision chain, using stored hash high bits through `EMH_EQHASH` before equality checks. Erase removes the bucket from its chain and moves the final pair into the deleted slot to keep `_pairs` compact.

## Dependencies
The header depends only on the C++ standard library plus optional compiler/platform intrinsics for branch prediction, prefetch, and integer hashing. Macros such as `EMH_HIGH_LOAD`, `EMH_INT_HASH`, `EMH_WYHASH_HASH`, `EMH_SORT`, and `EMH_PACK_TAIL` alter behavior.

## Integration points
Ninja can include this header wherever a map-like container is needed. It is header-only and namespace-scoped under `emhash8`, so integration is compile-time. Hash and equality customization comes from template parameters.

## Risks
The implementation uses raw `malloc/free`, placement new, macro-controlled layouts, manual destruction, and sentinel values stored in unsigned types cast through `int`; this is performance-oriented but fragile. Iterator order is contiguous insertion/storage order, not bucket order, and erase invalidates positions by moving the last element. Some methods such as `at` do not throw on missing keys and can index the end sentinel, so users must check containment. Third-party updates may change performance and ABI assumptions.

## Test/build signals
No local test is listed for this header. Build coverage comes from any translation unit that instantiates `HashMap`. Useful validation would include insertion, duplicate insertion, erase, rehash, copy/move, non-trivial key/value lifetimes, and macro-variant builds.
