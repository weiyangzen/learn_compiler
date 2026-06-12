# Research: sources/make/src/hash.c

## Purpose
`hash.c` implements GNU Make's generic hash table. It uses open addressing with double hashing, supports insertion, lookup, deletion, iteration, dumping, statistics, and Jenkins-style hashes for strings and byte buffers.

## Important APIs and Data Structures
The implementation fulfills the `hash.h` API: `hash_init()`, `hash_load()`, `hash_find_slot()`, `hash_find_item()`, `hash_insert()`, `hash_insert_at()`, `hash_delete()`, `hash_delete_at()`, `hash_delete_items()`, `hash_free_items()`, `hash_free()`, `hash_map()`, `hash_map_arg()`, `hash_print_stats()`, `hash_dump()`, `jhash()`, and `jhash_string()`.

`hash_deleted_item` is a sentinel used to mark tombstones distinct from never-used slots. `hash_rehash()` and `round_up_2()` are internal helpers. Allocation is wrapped through Make's `xmalloc`, `xcalloc`, and `xrealloc`.

## Control Flow
`hash_init()` rounds the requested size up to a power of two, allocates the vector, and sets a 93.75 percent usable capacity. `hash_find_slot()` applies the primary hash, probes by an odd secondary hash increment, remembers the first deleted slot, and returns either a matching slot or an insertable vacant slot.

Insertion delegates slot discovery to `hash_find_slot()` and uses `hash_insert_at()` to replace or add an item. If deleted/empty slot pressure exceeds the capacity threshold, `hash_rehash()` rebuilds the table and may double its size when fill reaches capacity. Deletion writes the tombstone sentinel and reduces `ht_fill`.

Iteration functions set `ht_in_map` while visiting live slots. Destructive operations assert that no map traversal is active. `hash_dump()` copies live items into a null-terminated vector and optionally sorts it.

`jhash()` hashes fixed-length byte buffers in 12-byte blocks. `jhash_string()` hashes a NUL-terminated string with endian-aware unaligned reads and returns a value adjusted by consumed length.

## Dependencies
The file includes `makeint.h`, `hash.h`, and `assert.h`. It relies on Make allocation/error helpers, gettext `_()` for diagnostics, libc memory/string functions, and optional endianness/configuration macros.

## Integration Points
Many Make subsystems can use `struct hash_table` through `hash.h` for files, variables, strings, or other keyed structures. The string hash macros in `hash.h` call `jhash()` and `jhash_string()` implemented here.

## Risks
The table is not safe for concurrent mutation. Callers must not insert, delete all, free, or free items while `hash_map()` or `hash_map_arg()` is active. `round_up_2(0)` returns 1, but very large sizes can overflow during rounding or doubling. Pointer ownership is caller-defined except for `hash_free_items()`, so misuse can leak or double free. Tombstones make rehash behavior important for long-lived tables with heavy delete churn.

## Test and Build Signals
Tests should cover lookup/insert/delete replacement semantics, tombstone reuse, rehash after many deletions, `hash_dump()` sorting, and map-time mutation assertions in debug builds. Hash tests should include unaligned strings, empty strings, short buffers, long buffers, and big-endian configuration where available.
