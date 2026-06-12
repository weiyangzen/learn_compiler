# Research: sources/newlib-cygwin/newlib/libc/search/hash_func.c

## Purpose
Provides Berkeley hash functions and selects the default hash routine.

## Important APIs/Data Structures
`__default_hash`, static `hash1`, `hash2`, `hash3`, `hash4`, and mixing constants such as `PRIME1`, `PRIME2`, and `HASH4*`.

## Control Flow
The file defines several historic hash algorithms; `__default_hash` points to `hash4`, which iterates over bytes and mixes them into a 32-bit value.

## Dependencies
`sys/types.h`, `db_local.h`, `hash.h`, `page.h`, and `extern.h`.

## Integration Points
Used by `hcreate_r` for SysV hash tables and by `hash.c` for DB bucket selection when no user hash is supplied.

## Risks
Changing the default hash changes bucket placement and can make existing on-disk hash files fail the stored `CHARKEY` validation. Hash quality affects collision behavior and expansion frequency.

## Test/Build Signals
Tests should verify stable hash values for `CHARKEY`, hsearch bucket selection, and DB open compatibility for existing hash files.
