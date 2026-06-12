# Research: sources/nasm/nasmlib/saa.c

## Purpose
Implements NASM's segmented auto-growing array for appending, reading, random access, and serializing binary data without requiring one contiguous allocation.

## Important APIs/Data Structures
Exports initialization/free, write/read struct and byte APIs, random read/write, file output, fixed-width little-endian writers, address writer, and unsigned/signed LEB128 writers. `struct SAA` tracks block pointers, block sizes, read/write positions, and data length.

## Control Flow
Initialization creates the first block sized for element alignment. Writes append within the current block or extend as needed; reads stream across blocks; random operations reposition read/write cursors first. Integer helpers encode little-endian bytes into the array.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, `ilog2.h`, `saa.h`, endian helpers, and NASM allocation/I/O wrappers.

## Integration Points
Core storage for output section data, symbol/string tables, CodeView records, and many generated binary buffers.

## Risks
Read functions assert bounds rather than reporting recoverable errors. `saa_fwrite` can zero-pad gaps, which callers must expect. Cursor state is mutable and shared per SAA.

## Test/Build Signals
Tests should cross block boundaries, random-read/write gaps, file serialization, LEB128 encodings, and element-aligned `saa_wstruct`/`saa_rstruct`.
