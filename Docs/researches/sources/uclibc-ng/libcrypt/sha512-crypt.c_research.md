# Research: sources/uclibc-ng/libcrypt/sha512-crypt.c

## Purpose
Implements the glibc-compatible SHA512-crypt password hashing algorithm for salts beginning with `$6$`, including optional `rounds=` parsing and both reentrant and static-buffer entry points.

## Important APIs/Data Structures
Exports hidden `__sha512_crypt_r(const char *key, const char *salt, char *buffer, int buflen)` and non-reentrant `__sha512_crypt`. Key constants are `$6$` salt prefix, `rounds=` prefix, `SALT_LEN_MAX` 16, default rounds 5000, min 1000, max 999999999, and the crypt base64 alphabet. It uses `struct sha512_ctx`, `64`-byte `alt_result`, `64`-byte `temp_result`, and stack-built P/S byte sequences.

## Control Flow
The reentrant path strips `$6$`, parses and clamps custom rounds, truncates salt at `$` or 16 bytes, copies unaligned key/salt onto aligned stack storage when needed, computes the initial alternate digest, builds repeated password and salt byte sequences, runs the configured number of digest rounds, then emits `$6$`, optional `rounds=...$`, salt, `$`, and 86 digest characters through the crypt base64 permutation. It returns `NULL` with `ERANGE` when the caller buffer is too small. The non-reentrant wrapper reallocates a static buffer to a computed upper bound and calls the reentrant function.

## Dependencies
Depends on `sha512.h`, `libcrypt.h`, `<assert.h>`, `<errno.h>`, `<stdbool.h>`, `<stdlib.h>`, `<string.h>`, and `<sys/param.h>` for `MIN`/`MAX`. It uses GNU-style helpers such as `alloca`, `mempcpy`, `stpncpy`, and `__set_errno` as provided by the libc build.

## Integration Points
Integrated as the `$6$` algorithm branch behind libcrypt. The `_r` form is suitable for caller-provided storage; the wrapper mirrors traditional static-buffer `crypt` behavior.

## Risks
Large `rounds=` values are intentionally allowed up to 999999999 and can be CPU-expensive. Stack allocation scales with key and salt length, with key length unbounded. The static wrapper is not thread-safe. Output compatibility depends on the exact byte permutation and base64 alphabet.

## Test/Build Signals
Build signals are hidden symbol linkage and availability of GNU libc helper APIs in uClibc. Test signals should cover default and custom rounds, lower/upper round clamping, salt truncation, buffer-too-small `ERANGE`, unaligned key/salt pointers, and known SHA512-crypt test vectors.
