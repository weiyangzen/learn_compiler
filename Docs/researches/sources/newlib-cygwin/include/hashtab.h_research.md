# Research: sources/newlib-cygwin/include/hashtab.h

## Purpose
Declares libiberty’s expandable generic hash table API. It provides pointer-based storage with caller-supplied hash, equality, deletion, allocation, traversal, and utility hash functions.

## Important APIs/Data Structures
`hashval_t` is the hash value type. Callback typedefs include `htab_hash`, `htab_eq`, `htab_del`, `htab_trav`, allocation/free variants, and allocation-with-argument variants. Reserved slot sentinels are `HTAB_EMPTY_ENTRY` and `HTAB_DELETED_ENTRY`. `struct htab` contains function pointers, entries, size/element/deleted counts, debug counters, allocators, allocator argument, and prime-size index. `htab_t` is a pointer to this struct. Public functions create, configure, delete, empty, find, insert/find slots, remove, traverse, query size/elements/collisions, and hash pointers/strings/arbitrary data.

## Control Flow
Clients create a table, look up or insert via slots, optionally remove/clear entries, traverse live entries, and delete the table. Insert behavior is controlled by `enum insert_option`.

## Dependencies
Includes `ansidecl.h` and uses `size_t`/`PTR` conventions from the surrounding portability layer.

## Integration Points
Used by filename hashing, symbol tables, compiler utilities, and other libiberty consumers needing generic hash storage.

## Risks
The struct is documented as implementation-private despite being visible. Callers must not store sentinel pointer values as real entries. Traversal that mutates can trigger resize unless using the noresize variant appropriately.

## Test/Build Signals
Signals include unit tests for insertion, lookup, deletion tombstones, resize behavior, traversal early stop, custom allocators, collision statistics, pointer/string hashing, and C++ inclusion.
