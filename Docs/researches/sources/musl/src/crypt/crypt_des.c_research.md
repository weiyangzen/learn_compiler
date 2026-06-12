# Research: sources/musl/src/crypt/crypt_des.c

## Purpose
Implements traditional and extended DES password hashing plus the low-level DES key and block transform routines shared with `encrypt`.

## Important APIs/Data Structures
The primary C symbols defined here are `ascii_to_bin`, `ascii_is_unsafe`, `setup_salt`, `__des_setkey`, `__do_des`, `des_cipher`, `_crypt_extended_r_uut`, `__crypt_des`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `_PASSWORD_EFMT1`. The file has 1017 source lines, so its build footprint is large within this subset.

## Control Flow
The flow validates salt or key material, normalizes encoding-specific fields, iterates the selected hash/cipher rounds, encodes the final digest or block result, and returns a buffer pointer. Internal helper calls visible in this file include `free`, `memcpy`.

## Dependencies
Direct includes: `stdint.h`, `string.h`, `crypt_des.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Exports or defines `ascii_to_bin`, `ascii_is_unsafe`, `setup_salt`, `__des_setkey`, `__do_des`, `des_cipher`, `_crypt_extended_r_uut`, `__crypt_des` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior.
