# Research: sources/yasm/libyasm/phash.h

## Purpose

`phash.h` declares the portable hash and checksum helpers used by libyasm.

## Important APIs/Data Structures

The API consists of `phash_lookup(const char *k, size_t length, unsigned long level)` and `phash_checksum(const char *k, size_t length, unsigned long *state)`.

## Control Flow

Callers either hash one key with a seed via `phash_lookup()` or maintain an eight-word checksum state and update it by passing buffers to `phash_checksum()`.

## Dependencies

The header uses `YASM_LIB_DECL` and `size_t`; including code must provide the standard type definitions.

## Integration Points

The functions are suitable for hash-table indexing and non-adversarial checksum tracking in libyasm infrastructure.

## Risks

The API exposes raw `unsigned long` state, so callers must initialize checksum state correctly and avoid assuming a cryptographic guarantee.

## Test and Build Signals

Signals include deterministic lookup/checksum outputs across compilers and correct integration with any hash-table implementation that uses these functions.
