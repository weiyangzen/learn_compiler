# Research: sources/pkgconf/libpkgconf/bsdstubs.c

## Purpose
`bsdstubs.c` provides compatibility wrappers for BSD/OpenBSD and libc functions that may not exist on all target platforms. It normalizes use of `strndup`, `reallocarray`, `pledge`, and `unveil` behind pkgconf-prefixed APIs.

## Important APIs and Data Structures
Public wrappers are `pkgconf_strndup()`, `pkgconf_reallocarray()`, `pkgconf_pledge()`, and `pkgconf_unveil()`. Conditional static inline fallback implementations are compiled based on generated `HAVE_DECL_*` macros from `libpkgconf/config.h`.

## Control Flow
If a function declaration is missing, the file defines a local fallback. The public wrapper then calls either the platform function or the fallback under the same name. `pledge()` and `unveil()` fallbacks are no-ops returning success. `reallocarray()` checks multiplication overflow before calling `realloc()`.

## Dependencies
The file depends on project standard includes, `libpkgconf/bsdstubs.h`, and generated `libpkgconf/config.h` feature macros. It uses allocation, memory copy, and `errno`.

## Integration Points
CLI code calls `pkgconf_pledge()` and `pkgconf_unveil()` without platform-specific conditionals. Allocation and string helpers elsewhere can use `pkgconf_strndup()` and `pkgconf_reallocarray()` consistently.

## Risks
The fallback `strndup()` copies exactly `len` bytes from `src`, so callers must pass a valid readable span of at least `len` bytes. No-op `pledge()` and `unveil()` mean non-OpenBSD platforms do not get the same sandboxing guarantees. `pkgconf_reallocarray()` callers must handle NULL on overflow or allocation failure; some current call sites assign directly.

## Test and Build Signals
Configure/build on platforms with and without the checked declarations. Unit tests should exercise `pkgconf_reallocarray()` overflow behavior and `pkgconf_strndup()` truncation. CLI smoke tests on non-OpenBSD should confirm no-op pledge/unveil paths do not block normal operation.
