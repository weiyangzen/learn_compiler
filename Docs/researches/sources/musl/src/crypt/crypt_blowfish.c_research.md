# Research: sources/musl/src/crypt/crypt_blowfish.c

## Purpose
Implements the Blowfish-based `$2a$`, `$2b$`, and `$2y$` password hashing backend, including custom base64 encoding, key schedule expansion, and rounds.

## Important APIs/Data Structures
The primary C symbols defined here are `BF_decode`, `BF_encode`, `BF_swap`, `BF_encrypt`, `BF_set_key`, `BF_crypt`, `__crypt_blowfish`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `BF_N`, `BF_safe_atoi64(dst, src)`, `BF_ROUND(L, R, N)`. The file has 807 source lines, so its build footprint is large within this subset.

## Control Flow
The flow validates salt or key material, normalizes encoding-specific fields, iterates the selected hash/cipher rounds, encodes the final digest or block result, and returns a buffer pointer. Internal helper calls visible in this file include `memcpy`.

## Dependencies
Direct includes: `string.h`, `stdint.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Exports or defines `BF_decode`, `BF_encode`, `BF_swap`, `BF_encrypt`, `BF_set_key`, `BF_crypt`, `__crypt_blowfish` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior.
