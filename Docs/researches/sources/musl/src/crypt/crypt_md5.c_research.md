# Research: sources/musl/src/crypt/crypt_md5.c

## Purpose
Implements the `$1$` MD5-based password hashing backend, including MD5 block processing, password/salt mixing, and crypt-format encoding.

## Important APIs/Data Structures
The primary C symbols defined here are `rol`, `processblock`, `pad`, `md5_init`, `md5_sum`, `md5_update`, `to64`, `md5crypt`, `__crypt_md5`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `F(x,y,z)`, `G(x,y,z)`, `H(x,y,z)`, `I(x,y,z)`, `FF(a,b,c,d,w,s,t)`, `GG(a,b,c,d,w,s,t)`, `HH(a,b,c,d,w,s,t)`, `II(a,b,c,d,w,s,t)`, `KEY_MAX`, `SALT_MAX`. The file has 286 source lines, so its build footprint is large within this subset.

## Control Flow
The flow validates salt or key material, normalizes encoding-specific fields, iterates the selected hash/cipher rounds, encodes the final digest or block result, and returns a buffer pointer. Internal helper calls visible in this file include `free`, `memcpy`.

## Dependencies
Direct includes: `string.h`, `stdint.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Exports or defines `rol`, `processblock`, `pad`, `md5_init`, `md5_sum`, `md5_update`, `to64`, `md5crypt` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior.
