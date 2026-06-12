# Research: sources/llvm-project/polly/lib/External/isl/include/isl/hmap_templ.c

## Purpose
`hmap_templ.c` is the macro-template implementation for typed isl hash maps declared by `hmap.h`. It implements reference-counted, copy-on-write associative arrays backed by `isl_hash_table`.

## Important APIs/Data Structures
The generated `struct ISL_HMAP` contains `ref`, `isl_ctx *ctx`, and `struct isl_hash_table table`. Each stored entry is an instantiation-specific pair struct containing `ISL_KEY *key` and `ISL_VAL *val`. Generated functions include `alloc`, `free`, `get_ctx`, `dup`, `cow`, `copy`, `try_get`, `has`, `get`, `drop`, `set`, `foreach`, `every`, optional equality, print/dump/to-string helpers, and optional stream/string reading.

## Control Flow
Allocation creates the typed map, stores and refs the context, sets `ref = 1`, and initializes the hash table. `copy` increments the reference count; mutating operations call `cow` so shared maps are duplicated before modification. Lookup computes `ISL_KEY_get_hash`, finds an entry through `isl_hash_table_find`, and uses `ISL_KEY_IS_EQUAL` to disambiguate collisions. `set` replaces an existing value if the key is present and the value differs, otherwise reserves a new hash table entry and allocates a pair. `drop` removes an existing pair after copy-on-write. `foreach` passes copies of key/value pairs to callbacks, while `every` passes kept pointers. Printing iterates pairs into `{key: value, ...}` syntax. Optional parsing reads the same syntax through `isl_stream`.

## Dependencies
The template includes `isl/ctx.h`, `isl/hash.h`, and `isl/stream.h`. It depends on instantiation-provided key/value operations: copy, free, equality, key hash, print, and optionally read functions. It also uses isl printer and stream functions through macros visible from the including compilation unit.

## Integration Points
Concrete typed maps such as `isl_id_to_id`, `isl_id_to_ast_expr`, and `isl_id_to_pw_aff` instantiate this file by defining template macros before inclusion. The implementation bridges generic `void *` hash-table storage with type-specific public APIs. It also follows isl's ownership convention by consuming input keys/values in mutators and returning newly owned copies from lookup/traversal.

## Risks
Reference counting is manual; missed `copy`, `free`, or copy-on-write calls can cause leaks or shared-state mutation. Error paths must free both incoming keys/values and possibly the map, and many functions depend on key/value free functions being safe on NULL where the wider isl convention expects it. `set` checks value equality before copy-on-write, so an equality implementation with side effects or context errors can alter behavior. The read format is tied to the print format and uses commas, colons, and braces, so key/value printers/readers must be compatible with that syntax.

## Test/Build Signals
Tests should be run through concrete instantiations rather than this template alone. Useful signals include copy-on-write tests where a copied map is mutated without changing the original, lookup tests for present/missing keys, replacement and no-op replacement tests, drop tests, traversal callback ownership checks, equality checks, print/read round trips when enabled, and leak checks on error and cleanup paths.
