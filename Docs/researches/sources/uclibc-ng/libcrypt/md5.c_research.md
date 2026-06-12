# Research: sources/uclibc-ng/libcrypt/md5.c

## Purpose
Implements the BSD-style MD5 password hashing backend for `$1$` crypt strings, including a compact internal MD5 digest implementation and the Unix `md5-crypt` output formatting routine.

## Important APIs/Data Structures
Defines `struct MD5Context` with four state words, a two-word bit count, and a 64-byte block buffer. Internal helpers include `__md5_Init`, `__md5_Update`, `__md5_Pad`, `__md5_Final`, `__md5_Transform`, and `__md5_to64`; the exported hidden entry point is `__md5_crypt(const unsigned char *pw, const unsigned char *salt)`. Constants include `MD5_MAGIC_STR` (`$1$`) and the crypt base64 alphabet `./0-9A-Za-z`.

## Control Flow
The digest path accumulates bytes, transforms full 64-byte blocks, pads to MD5 length encoding, and emits a 16-byte digest. `__md5_crypt` strips an optional `$1$` prefix, limits salt to eight bytes or the next `$`, hashes password/magic/salt plus alternate `MD5(pw,salt,pw)`, applies the historical bit-length mixing step, then runs 1000 strengthening rounds before permuting the final digest into 22 crypt-base64 characters.

## Dependencies
Includes libc headers for strings, types, stdio, unistd, public `crypt.h`, and internal `libcrypt.h`. The algorithm relies on endian encode/decode helpers, alloca-free stack contexts, and a static output buffer.

## Integration Points
Integrated as the MD5 branch of libcrypt. Callers receive a pointer to a static `passwd` buffer, matching traditional non-reentrant `crypt` semantics; higher-level crypt dispatch must serialize or document that behavior.

## Risks
The static result buffer is not thread-safe. MD5-crypt is retained for compatibility, not modern password security. The code has compile-time size/speed variants and manual transform loops, so changes can silently alter crypt compatibility vectors. Salt truncation to eight bytes is required behavior but easy to misinterpret as a bug.

## Test/Build Signals
Build signals include successful compilation under the configured `MD5_SIZE_OVER_SPEED` path and hidden symbol linkage. Test signals should compare known `$1$` hashes, salt-prefix stripping, eight-byte salt truncation, and repeated calls that overwrite the static buffer.
