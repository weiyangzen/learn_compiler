# Research: sources/uclibc-ng/libcrypt/crypt.c

## Purpose

`crypt.c` implements the public `crypt()` dispatcher for uClibc-ng's real libcrypt implementation. It examines the salt format and forwards password hashing to DES, MD5, SHA-256, or SHA-512 crypt helpers when those implementations are enabled.

## Important APIs and Data Structures

- `char *crypt(const char *key, const char *salt)` is the exported API.
- `const unsigned char *ukey` and `usalt` adapt the public character pointers to the internal helper signatures.
- `__des_crypt()`, `__md5_crypt()`, `__sha256_crypt()`, `and __sha512_crypt() are internal implementations declared through libcrypt.h`.
- `__set_errno(EINVAL)` reports unsupported or malformed modular crypt salt formats.

## Control Flow

The function first checks whether `salt[0] is $`, `indicating a modular crypt format. For such salts it requires salt[1] to be nonzero and salt[2] to be $`, `matching one-character identifiers such as $1$`, `$5$`, `and $6$; the comment explicitly excludes blowfish-style two-character identifiers. It increments the local salt pointer to the identifier and dispatches $1$ to MD5`, `$5$ to SHA-256 when compiled in`, `and $6$` to SHA-512 when compiled in.

If the salt starts with `$` but does not match a supported identifier, the function sets `errno` to `EINVAL` and returns NULL. If the salt does not start with `$`, it falls back to traditional DES crypt using `__des_crypt()`.

## Dependencies

The file depends on `<unistd.h>`, `<crypt.h>`, `<errno.h>`, `and libcrypt.h. It requires the internal DES and MD5 helpers when UCLIBC_HAS_CRYPT_IMPL selects this file`, `and conditionally requires SHA helper objects and preprocessor definitions for SHA-256 and SHA-512 dispatch. It uses uClibc's __set_errno` macro to report errors.

## Integration Points

`crypt() is the primary public entry point assembled into libcrypt by Makefile.in. It integrates with des.c for legacy two-character salts`, `md5.c for $1$`, `and optional SHA crypt files for $5$ and $6$. The salt parsing contract must match what the helper implementations expect`, `because the original usalt` pointer is passed through so helpers can parse the full salt string.

## Risks

The function dereferences `salt[0]`, `salt[1]`, `and salt[2] without checking for a NULL salt pointer`, `matching traditional C library assumptions but exposing crashes for invalid callers. It rejects modular crypt identifiers longer than one character`, `so formats such as blowfish are intentionally unsupported. Unsupported $ salts return NULL with EINVAL`, `while non-$` malformed DES salts are delegated to DES behavior. Thread safety depends on the selected helper implementations, many of which return static buffers.

## Test and Build Signals

Build validation should cover full crypt builds with DES/MD5 only, with SHA-256 enabled, with SHA-512 enabled, and with both SHA variants enabled, ensuring referenced helper symbols are present. Runtime tests should verify DES salts, `$1$ MD5 salts`, `$5$ and $6$ salts when configured`, `rejection of unknown $x$ salts with EINVAL`, `and rejection of two-character modular identifiers such as blowfish-style salts. ABI tests should confirm the exported crypt() symbol comes from this file rather than crypt_stub.c` in full implementations.
