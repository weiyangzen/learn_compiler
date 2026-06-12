# Research: sources/nasm/nasmlib/perfhash.c

## Purpose
Runtime lookup helper for generated perfect hash tables, mapping case-insensitive strings to enum values.

## Important APIs/Data Structures
Exports `perfhash_find(const struct perfect_hash *hash, const char *str)`. Uses fields `crcinit`, `hashmask`, `hashvals`, `tbllen`, `tbloffs`, `errval`, and `strings`.

## Control Flow
Computes case-insensitive CRC64, derives two indexes from low/high halves, sums two generated hash values, verifies table bounds and exact case-insensitive string match, then returns `tbloffs + ix` or `errval`.

## Dependencies
Depends on `perfhash.h` and `hashtbl.h` for CRC64 and string comparison declarations.

## Integration Points
Used by C emitted from `perfhash.pl` for keyword/enumeration lookup tables.

## Risks
Correctness depends on generated hash tables matching the CRC implementation and lowercase assumptions. Corrupt hash data can produce false misses, but exact string comparison prevents false hits.

## Test/Build Signals
Generated table tests should check every input string maps to its enum and unknown strings return the configured error value.
