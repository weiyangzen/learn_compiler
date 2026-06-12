# Research: sources/musl/src/crypt/crypt_r.c

## Purpose
Selects the concrete password-hash backend from the salt prefix and exposes the reentrant `crypt_r` entry point through a weak alias.

## Important APIs/Data Structures
The primary C symbols defined here are `__crypt_r`. Weak aliases visible in the source are `__crypt_r, crypt_r`. Important compile-time helpers/macros are none visible in this file. The file has 24 source lines, so its build footprint is small within this subset.

## Control Flow
The flow validates salt or key material, normalizes encoding-specific fields, iterates the selected hash/cipher rounds, encodes the final digest or block result, and returns a buffer pointer. Internal helper calls visible in this file include `weak_alias`.

## Dependencies
Direct includes: `crypt.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Integrates with ABI compatibility through weak aliases: `__crypt_r, crypt_r`. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior.
