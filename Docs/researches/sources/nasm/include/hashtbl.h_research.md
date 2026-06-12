# Research: sources/nasm/include/hashtbl.h

## Purpose
`hashtbl.h` declares NASM's generic dictionary hash table and CRC helpers used for string and binary-key lookup.

## Important APIs/Data Structures
- `struct hash_node` stores hash, key pointer, key length, and data pointer.
- `struct hash_table` stores open-addressing table metadata: table pointer, load, size, and max load.
- `struct hash_insert` carries insertion location state from lookup to insertion.
- `struct hash_iterator` supports table iteration.
- CRC helpers include case-sensitive and case-insensitive string/binary variants and `crc64_byte()`.
- Lookup/add/free APIs include `hash_find*`, `hash_add`, `hash_iterate`, `hash_free`, and `hash_free_all`.

## Control Flow
Clients typically call `hash_find*()` with an optional `hash_insert`; if the returned slot is absent, they call `hash_add()` using the captured insertion state. Iteration is initialized with `hash_iterator_init()` and advanced with `hash_iterate()` or `hash_for_each`.

## Dependencies
It includes `nasmlib.h` for common types, attributes, booleans, and list utilities.

## Integration Points
`strlist.h` embeds a `hash_table` to provide unique string lists. Token tables, label management, macro systems, and other NASM subsystems can use this generic dictionary.

## Risks
Keys are stored as pointers plus lengths, so caller-managed key lifetime matters unless `hash_free_all(..., true)` owns/free keys by convention. Insert state is only valid for the table state that produced it. Case-insensitive hashing must match equality behavior.

## Test/Build Signals
Unit tests should cover collisions, rehashing, binary keys with embedded NULs, case-insensitive lookup, iteration after inserts, and both free modes.
