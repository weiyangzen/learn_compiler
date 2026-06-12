# Research: sources/uclibc-ng/libcrypt/crypt_stub.c

## Purpose

`crypt_stub.c` provides a stub libcrypt implementation for configurations where the crypt API is present but real password hashing is disabled. It preserves the public symbols while reporting that the operations are not implemented.

## Important APIs and Data Structures

- `char *crypt(const char *key attribute_unused, const char *salt attribute_unused)` sets `errno` to `ENOSYS` and returns NULL.
- `void setkey(const char *key attribute_unused)` sets `errno` to `ENOSYS`.
- `void encrypt(char *block attribute_unused, int flag attribute_unused)` sets `errno` to `ENOSYS`.
- `attribute_unused` annotations suppress warnings for intentionally unused API parameters.

## Control Flow

Each function immediately calls `__set_errno(ENOSYS)` and returns the API's failure value where applicable. There is no hashing, key setup, encryption, allocation, or fallback behavior.

## Dependencies

The file depends on `<crypt.h> and <unistd.h> for public declarations and libc attributes`, `libcrypt.h for internal libcrypt context`, `and <syscall.h> for uClibc errno support. Its inclusion is controlled by UCLIBC_HAS_CRYPT_STUB in Makefile.in`.

## Integration Points

The stub preserves link compatibility for programs that reference `crypt()`, `setkey()`, `or encrypt()` even when uClibc-ng is configured without the real crypt implementation. It must be mutually exclusive with the full implementation object set to avoid duplicate public symbols.

## Risks

Programs may link successfully but fail at runtime if they assume crypt support is functional and do not handle `ENOSYS`. The stub returns NULL for `crypt()` rather than a deterministic placeholder hash, which is correct for failure but can expose weak caller error handling. Build configuration must avoid combining this file with `crypt.c` and `des.c`, since both define overlapping public APIs.

## Test and Build Signals

Build tests should confirm stub-only libcrypt links and exports `crypt`, `setkey`, `and encrypt without pulling in DES`, `MD5`, `or SHA objects. Runtime tests should call each API and verify errno == ENOSYS`, `crypt()` returns NULL, and the void functions do not modify their input buffers. Configuration tests should confirm no duplicate-symbol errors occur between stub and full crypt builds.
