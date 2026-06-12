# Research: sources/pahole/gobuffer.h

## Purpose
`gobuffer.h` declares a grow-only byte buffer abstraction. It supports append-only storage, offset-based references, sorting fixed-size entries, copying, and compression.

## Important APIs/Data Structures
- `struct gobuffer` contains `entries`, `nr_entries`, `index`, and `allocated_size`.
- Lifecycle: `gobuffer__new()`, `gobuffer__init()`, `gobuffer__delete()`, and `__gobuffer__delete()`.
- Mutation: `gobuffer__allocate()` reserves bytes and `gobuffer__add()` copies bytes into the buffer.
- Access: `gobuffer__entries()`, `gobuffer__nr_entries()`, `gobuffer__size()`, and `gobuffer__ptr()`.
- Utilities: `gobuffer__copy()`, `gobuffer__sort()`, and `gobuffer__compress()`.

## Control Flow
The header provides inline getters and declarations only. The buffer starts at index `1`, preserving offset `0` as a null reference; callers allocate or add bytes and later resolve offsets through `gobuffer__ptr()`.

## Dependencies
The header has no external includes of its own. The implementation supplies standard allocation and zlib dependencies.

## Integration Points
`libctf.c` embeds three `gobuffer` instances in `struct ctf` for objects, types, and functions. Offset-returning allocation is used when CTF records need a placeholder region filled later by member or parameter writers.

## Risks
`gobuffer__size()` returns the current index, not the number of used payload bytes excluding the reserved zero offset. Callers must understand that offset zero is intentionally unavailable. Sorting assumes all entries are uniform fixed-size records and that `nr_entries` matches the number of records, which is only true when entries were added consistently.

## Test/Build Signals
Tests should verify the initial size/index behavior, offset stability after reallocations, `gobuffer__ptr(0) == NULL`, late writes into reserved regions, copy behavior for empty buffers, sort behavior for fixed records, and compression with zlib.
