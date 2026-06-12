# Research: sources/nasm/include/perfhash.h

## Purpose
`perfhash.h` declares a compact perfect-hash lookup structure and lookup function for generated keyword/token tables.

## Important APIs/Data Structures
- `struct perfect_hash` stores CRC seed, hash mask, table length, table offset, error value, hash value table, and string table.
- `perfhash_find(const struct perfect_hash *, const char *)` returns the matched table value or configured error value.

## Control Flow
The implementation is external. Expected flow is hash the input string using table metadata, index generated arrays, compare candidate strings, and return the associated value or `errval`.

## Dependencies
It includes `compiler.h` and `nasmlib.h`; the latter provides common utility declarations and comments mention invalid enum string support.

## Integration Points
Generated token/directive/register lookup code can use this interface to replace linear or binary searches with compact perfect hashes.

## Risks
The structure must match generated data exactly. A wrong seed, mask, offset, or table length makes all lookups unreliable. Callers need to handle `errval` as a real error sentinel.

## Test/Build Signals
Generated table tests should verify every generated keyword maps to the expected enum and representative misses return `errval`.
