# Research: sources/llvm-project/polly/lib/External/isl/include/isl/hash.h

## Purpose
`hash.h` provides isl's low-level hash helpers and open-addressed hash table interface used by higher-level containers. It defines hash-composition macros, string/memory hashing functions, and the generic `isl_hash_table` storage shape.

## Important APIs/Data Structures
Hash helpers include `isl_hash_init`, `isl_hash_byte`, `isl_hash_hash`, `isl_hash_bits`, `isl_hash_string`, `isl_hash_mem`, and `isl_hash_builtin`. `struct isl_hash_table_entry` stores a `uint32_t hash` and opaque `void *data`. `struct isl_hash_table` stores the table size as `bits`, active count `n`, and an entry array. Table APIs cover allocation/free, initialization/clear, lookup/reservation through `isl_hash_table_find`, iteration through `isl_hash_table_foreach`, universal predicate checks through `isl_hash_table_every`, and removal through `isl_hash_table_remove`. `isl_hash_table_entry_none` is the sentinel returned for missing entries when no reservation is requested.

## Control Flow
Callers initialize a hash value, feed bytes or subhashes into it, and reduce it to table bits when needed. Container code initializes or allocates a table, computes a key hash, calls `isl_hash_table_find` with an equality callback and an optional reserve flag, then either reads, inserts, or removes the returned entry. Iteration delegates data handling to caller-provided callbacks that receive entry data by address.

## Dependencies
The header depends on `stdlib.h`, `isl/stdint.h`, and `isl/ctx.h`. The context dependency lets table allocation, lookup growth, and callback traversal report isl-style errors through an `isl_ctx`.

## Integration Points
`hmap_templ.c` uses this table as its backing store for typed associative arrays. Any isl type used as a key by generated maps must provide a stable `get_hash` function and an equality predicate suitable for `isl_hash_table_find`. The table's `void *data` storage lets multiple typed containers share one generic implementation.

## Risks
The hash macros are not function calls and can evaluate their arguments in macro contexts. Correct table lookup requires the supplied hash and equality predicate to agree; otherwise duplicate logical keys or missed entries can occur. Iteration callbacks can mutate entry pointers through `void **entry`, so container implementations must carefully control callback behavior. The sentinel `isl_hash_table_entry_none` must be handled distinctly from both NULL and a real entry.

## Test/Build Signals
Tests should cover hashing of strings, memory, builtins, and subhash composition, plus table insert/find/remove/foreach/every flows through a typed user such as an hmap instantiation. Build signals include successful inclusion of `isl/stdint.h` and compatibility with C++ linkage guards.
