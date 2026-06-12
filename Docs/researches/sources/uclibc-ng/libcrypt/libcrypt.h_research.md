# Research: sources/uclibc-ng/libcrypt/libcrypt.h

## Purpose
Declares the hidden internal entry points used by uClibc-ng libcrypt to dispatch password hashing implementations. It is not a public `<crypt.h>` replacement; it is a small internal header shared by DES, MD5, SHA-256, and SHA-512 crypt code.

## Important APIs/Data Structures
Exports hidden prototypes for `__md5_crypt`, `__sha256_crypt`, `__sha512_crypt`, `__des_crypt`, plus reentrant `__sha256_crypt_r` and `__sha512_crypt_r`. It also defines signedness-silencing wrappers for `strcpy`, `strlen`, `strncat`, and `strncmp` so legacy unsigned-character crypt code can call string functions without repeated casts.

## Control Flow
There is no runtime control flow. Inclusion gives implementation files a common declaration surface and normalizes calls to selected string APIs through cast macros.

## Dependencies
Depends on compiler support for `attribute_hidden`, normally supplied by uClibc internal headers included before or around this header. The string macro names depend on libc string functions remaining visible despite macro self-reference expansion rules.

## Integration Points
Included by libcrypt implementations such as `md5.c`, `sha256-crypt.c`, and `sha512-crypt.c`; the hidden symbols declared here are the internal targets behind the public crypt selection layer elsewhere in libcrypt.

## Risks
The string macro redefinitions are intentionally narrow but globally affect any source after inclusion, so adding new includes below this header can produce surprising casts. Prototype drift against the implementation files would break hidden symbol linkage rather than public API compilation.

## Test/Build Signals
Build coverage comes from compiling libcrypt with `attribute_hidden` defined and with all named crypt implementations present. Useful behavioral signals are successful crypt algorithm dispatch and no signed-pointer warnings in these implementation files.
