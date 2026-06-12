# Research: sources/musl/src/crypt/encrypt.c

## Purpose
Implements historical DES `setkey` and `encrypt` compatibility functions by adapting bit-array keys and blocks to the DES helper layer.

## Important APIs/Data Structures
The primary C symbols defined here are `setkey`, `encrypt`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 53 source lines, so its build footprint is medium within this subset.

## Control Flow
The flow validates salt or key material, normalizes encoding-specific fields, iterates the selected hash/cipher rounds, encodes the final digest or block result, and returns a buffer pointer. Internal helper calls visible in this file include none visible in this file.

## Dependencies
Direct includes: `stdint.h`, `stdlib.h`, `unistd.h`, `crypt_des.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Exports or defines `setkey`, `encrypt` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior.
