# Research: sources/nasm/include/raa.h

## Purpose
`raa.h` declares NASM's random-access array abstraction for sparse integer or pointer values indexed by 64-bit positions.

## Important APIs/Data Structures
- Opaque `struct RAA` represents the storage tree/array.
- `raaindex` is `uint64_t`.
- `raa_init()` returns `NULL`, representing an empty array.
- Read APIs: `raa_read()` for integer values and `raa_read_ptr()` for pointers.
- Write APIs: `raa_write()` and `raa_write_ptr()` return the possibly new root.
- `raa_free()` releases storage.

## Control Flow
Clients treat the root pointer as persistent mutable state: initialize to `NULL`, assign the return value of each write back to the root, read by index, and free at the end.

## Dependencies
It includes `compiler.h` for types and attributes.

## Integration Points
Assembler subsystems needing sparse pass-indexed or offset-indexed storage can use RAA without exposing the implementation. It is not directly used in the disassembler files listed here.

## Risks
Forgetting to store the returned root from write operations can lose updates or allocated structure. Opaque default read values must be understood from the implementation. Pointer and integer storage share only API shape, not type safety.

## Test/Build Signals
Unit tests should cover sparse high indexes, overwrites, default reads, pointer reads/writes, and freeing empty and populated arrays.
