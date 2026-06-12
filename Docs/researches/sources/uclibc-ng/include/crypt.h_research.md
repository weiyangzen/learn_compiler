# Research: sources/uclibc-ng/include/crypt.h

## Purpose
This header declares uClibc password/hash encryption interfaces.

## Important APIs/Data Structures
It declares `crypt(const char *key`, `const char *salt)`, `setkey(const char *key)`, `and encrypt(char *block`, `int edflag)` with nonnull attributes.

## Control Flow
No implementation flow is present. The comments document that `crypt` uses MD5 when the salt begins with `$1$`, otherwise DES-style behavior is implied.

## Dependencies
It depends on `<features.h>` for declaration and attribute macros and on libcrypt/libc implementations of the declared functions.

## Integration Points
Applications and authentication code include this for traditional Unix password hashing and DES block operations.

## Risks
DES and MD5 crypt are obsolete for new password storage. `crypt` typically returns static storage, depending on implementation, so callers should consider thread-safety alternatives if available elsewhere.

## Test/Build Signals
Link tests should resolve `crypt`, `setkey`, `and encrypt`; runtime checks can compare known crypt outputs for fixed salts.
