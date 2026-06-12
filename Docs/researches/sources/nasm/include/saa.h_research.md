# Research: sources/nasm/include/saa.h

## Purpose
`saa.h` declares NASM's sequential-access array abstraction, a block-backed append/read structure for storing large streams of fixed-size records or bytes without requiring one contiguous allocation.

## Important APIs/Data Structures
- `struct SAA` tracks element length, block sizing, write/read positions, block pointer arrays, total length, and data length.
- Creation/destruction: `saa_init()` and `saa_free()`.
- Write APIs: `saa_wstruct`, `saa_wbytes`, `saa_wcstring`, typed integer writers, LEB128 writers, and `saa_writeaddr`.
- Read APIs: `saa_rewind`, `saa_rstruct`, `saa_rbytes`, `saa_rnbytes`.
- Random and file APIs: `saa_fread`, `saa_fwrite`, and `saa_fpwrite`.

## Control Flow
Clients append data through write functions, rewind when needed, then consume sequential records or byte blocks. Random access helpers allow patching or reading at offsets. The implementation manages block allocation transparently.

## Dependencies
It includes `compiler.h` for types and allocation attributes.

## Integration Points
Assembler output, debug info, listing, or table-building code can use SAA where data grows incrementally and later needs sequential emission. It is independent of the disassembler path in this file group.

## Risks
The comments state some members are only valid in the first link/list head; callers should treat the struct as implementation-owned despite being visible. Mixing element-structured and arbitrary byte reads requires consistent `elem_len` expectations.

## Test/Build Signals
Tests should append records and bytes across block boundaries, rewind/read them back, perform random reads/writes, dump to files, and validate LEB128 and fixed-width integer encodings.
