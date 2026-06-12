# Research: sources/musl/src/crypt/crypt_sha512.c

## Purpose
Implements the `$6$` SHA-512 password hashing backend with configurable rounds parsing and crypt-format output generation.

## Important APIs/Data Structures
The primary C symbols defined here are `ror`, `processblock`, `pad`, `sha512_init`, `sha512_sum`, `sha512_update`, `to64`, `hashmd`, `sha512crypt`, `__crypt_sha512`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `Ch(x,y,z)`, `Maj(x,y,z)`, `S0(x)`, `S1(x)`, `R0(x)`, `R1(x)`, `KEY_MAX`, `SALT_MAX`, `ROUNDS_DEFAULT`, `ROUNDS_MIN`, `ROUNDS_MAX`. The file has 372 source lines, so its build footprint is large within this subset.

## Control Flow
The flow validates salt or key material, normalizes encoding-specific fields, iterates the selected hash/cipher rounds, encodes the final digest or block result, and returns a buffer pointer. Internal helper calls visible in this file include `memcpy`.

## Dependencies
Direct includes: `ctype.h`, `stdlib.h`, `stdio.h`, `string.h`, `stdint.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Exports or defines `ror`, `processblock`, `pad`, `sha512_init`, `sha512_sum`, `sha512_update`, `to64`, `hashmd` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior.
