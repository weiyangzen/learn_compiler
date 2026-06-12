# Research: sources/nasm/nasmlib/crc32b.c

## Purpose
Implements byte-buffer CRC32 calculation using a checked-in 256-entry lookup table.

## Important APIs/Data Structures
Defines `crc32_tab[256]` and exports `crc32b(uint32_t crc, const void *data, size_t len)`.

## Control Flow
`crc32b` iterates each input byte, updates the hash by shifting the current CRC and indexing `crc32_tab` with `(hashval ^ byte) & 0xff`, then returns the final CRC.

## Dependencies
Depends on `compiler.h`, `hashtbl.h`, fixed-width integer types, and caller-provided initialization/finalization conventions.

## Integration Points
Available through NASM hash/library headers for checksums or hash-style computations over arbitrary bytes.

## Risks
The function does not invert the CRC at start or end; callers must use the same convention as expected by their format. The table is static data that should only be regenerated with matching polynomial assumptions.

## Test/Build Signals
Compare known CRC32 vectors using NASM's expected initial value. Build signal is successful inclusion wherever `hashtbl.h` declares `crc32b`.
