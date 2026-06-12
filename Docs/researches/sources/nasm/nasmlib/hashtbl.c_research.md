# Research: sources/nasm/nasmlib/hashtbl.c

## Purpose
Implements NASM's open-addressing hash table for binary and string keys, including case-insensitive lookup variants.

## Important APIs/Data Structures
Uses `struct hash_table`, `struct hash_node`, `struct hash_insert`, and `struct hash_iterator`. Exports `hash_findb`, `hash_find`, `hash_findib`, `hash_findi`, `hash_add`, `hash_iterate`, `hash_free`, and `hash_free_all`.

## Control Flow
Find operations compute CRC64, probe by position plus odd increment, and optionally prepare insertion metadata. `hash_add` inserts into the remembered empty slot, expands/rebalances when load exceeds threshold, and invalidates outstanding insert descriptors. Iteration scans table slots.

## Dependencies
Depends on `nasm.h`, `hashtbl.h`, CRC64 helpers, `nasm_memicmp`, and NASM allocation helpers.

## Integration Points
Used broadly for symbol/file/string maps, generated lookup support, and unique string lists. The prepared-insert contract lets callers avoid double hashing.

## Risks
Keys must outlive the table unless freed with `hash_free_all(free_keys=true)`. Any `hash_add` invalidates other pending `hash_insert` objects and iterators.

## Test/Build Signals
Tests should exercise binary keys with embedded NULs, case-insensitive keys, expansion, iterator invalidation assumptions, and `hash_free_all` ownership modes.
