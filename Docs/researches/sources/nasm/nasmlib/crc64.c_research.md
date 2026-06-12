# Research: sources/nasm/nasmlib/crc64.c

## Purpose
Provides NASM's CRC64 routines for string and buffer hashing, including case-insensitive variants used by hash tables and generated perfect hashes.

## Important APIs/Data Structures
Defines `crc64_tab[256]` and exports `crc64`, `crc64i`, `crc64b`, and `crc64ib`. The byte update macro/function is supplied by `hashtbl.h`.

## Control Flow
String functions walk until NUL; buffer functions walk a caller-supplied length. Case-insensitive forms lower each byte through `nasm_tolower` before applying `crc64_byte`.

## Dependencies
Depends on `compiler.h`, `nctype.h`, and `hashtbl.h`. Correct case-insensitive behavior depends on `nasm_ctype_init` having initialized lower-case tables.

## Integration Points
Core hashing primitive for `hashtbl.c`, `perfhash.c`, and generated package/hash lookup code such as `macros.pl` output.

## Risks
CRC64 is used as a hash, not cryptographic validation. Case folding is byte-table based and follows NASM character classification, not locale-aware Unicode rules.

## Test/Build Signals
Known table/vector tests should cover string, byte-buffer, and case-insensitive equivalence. Perfect-hash generation failures can signal CRC behavior drift.
