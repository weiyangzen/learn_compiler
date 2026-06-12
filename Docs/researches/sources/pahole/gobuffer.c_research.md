# Research: sources/pahole/gobuffer.c

## Purpose
`gobuffer.c` implements a grow-only byte buffer used for compact binary record assembly. It supports offset-based reservation, append-copy operations, sorting fixed-size records, copying to a caller buffer, and zlib compression.

## Important APIs/Data Structures
- `gobuffer__init()` initializes the buffer with `index = 1`, reserving offset zero as null.
- `gobuffer__new()`, `__gobuffer__delete()`, and `gobuffer__delete()` manage allocation and release.
- `gobuffer__allocate()` grows storage in 8 KiB chunks and returns the previous offset.
- `gobuffer__add()` reserves bytes, increments `nr_entries`, and copies data.
- `gobuffer__ptr()` converts a nonzero offset to a pointer into `entries`.
- `gobuffer__copy()`, `gobuffer__sort()`, and `gobuffer__compress()` provide output utilities.

## Control Flow
Appending first reserves enough contiguous bytes, reallocating if `index + len` reaches or exceeds `allocated_size`, then advances `index`. Compression initializes a zlib deflate stream over the current logical buffer size, repeatedly grows an output buffer by 8 KiB, calls `deflate(..., Z_FINISH)`, and returns the compressed buffer with its final size.

## Dependencies
The file depends on `gobuffer.h`, standard allocation/string/search headers, zlib, `errno.h`, and `dutil.h` for `zfree()`.

## Integration Points
`libctf.c` uses gobuffers to build CTF object, function, and type sections. The returned offsets are used later to fill CTF members, parameters, and enumerators in previously reserved space.

## Risks
The allocation growth condition uses `index >= allocated_size`, so exact-boundary writes force another allocation; this is safe but may allocate more than expected. `gobuffer__sort()` sorts from `entries`, even though offset zero is reserved; callers must ensure sorted buffers are true arrays starting at `entries` or accept that sentinel byte participates. Compression returns heap memory that callers must free.

## Test/Build Signals
Build must link zlib. Tests should cover append/realloc behavior, reserved-offset writes, empty-copy behavior, compression/decompression round trips, and sort behavior with fixed-size records.
