# Research: sources/nasm/include/strlist.h

## Purpose
`strlist.h` declares an ordered string list with optional uniqueness backed by NASM's hash table. It stores strings, offsets, sizes, and a private value per entry.

## Important APIs/Data Structures
- `struct strlist_entry` is a singly linked node with offset, size, private `intorptr`, and inline string storage.
- `struct strlist` contains a hash table, head/tail links, string count, total size, and uniqueness flag.
- Inline accessors expose head, tail, count, and size.
- APIs allocate, add, printf-add, find, linearize, write, and free lists.
- `strlist_for_each` wraps the generic list iterator.

## Control Flow
Clients allocate a list with uniqueness policy, add strings in order, optionally find existing entries via the hash table, iterate through insertion order, linearize or write the list, then free through `strlist_free()`.

## Dependencies
It includes `compiler.h`, `nasmlib.h`, and `hashtbl.h`.

## Integration Points
`nasm.h` uses `struct strlist` for dependency lists and preprocessor include paths. Many subsystems can use it for ordered unique or duplicate-preserving string collection.

## Risks
The tail accessor uses `container_of(list->tailp, struct strlist_entry, next)`, so tail pointer invariants must be maintained by implementation. Uniqueness behavior changes whether duplicate adds return existing entries or append new ones.

## Test/Build Signals
Tests should cover unique and non-unique modes, formatted inserts, lookup, ordering, offsets/sizes after linearization, separator writes, and freeing via pointer-to-list.
