# Research: sources/musl/src/crypt/crypt_des.h

## Purpose
Declares the DES helper interface and opaque-style DES context used across the DES crypt and encrypt compatibility sources.

## Important APIs/Data Structures
This header exposes macros, declarations, and shared structures used by sibling sources. Visible macros include `CRYPT_DES_H`; visible declarations include `l`. The file has 15 source lines, so its build footprint is small within this subset.

## Control Flow
There is no standalone runtime control flow; the header contributes compile-time tables, macros, types, or declarations. Consumers include it and execute the table lookups or helper macros in their own control paths. Visible dependency hooks include none visible in this file.

## Dependencies
Direct includes: `stdint.h`. The crypt files are mutually integrated through `__crypt_*` backends and, for DES compatibility, `crypt_des.h`.

## Integration Points
Integrates through compile-time inclusion or object-file linkage in musl's libc build. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Password-hash compatibility is byte-for-byte sensitive, and buffer sizing, salt parsing, and constant-time expectations need care. Legacy algorithms are intentionally present for ABI compatibility but are not modern password-storage recommendations.

## Test/Build Signals
Run known-answer vectors for each supported salt prefix and verify output length, prefix preservation, invalid-salt handling, and reentrant buffer behavior. Header changes should be validated by compiling every listed consumer that includes it directly or indirectly.
