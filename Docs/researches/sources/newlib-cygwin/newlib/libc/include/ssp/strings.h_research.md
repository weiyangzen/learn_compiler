# Research: sources/newlib-cygwin/newlib/libc/include/ssp/strings.h

## Purpose
This header fortifies legacy BSD string functions from `<strings.h>`.

## Important APIs/data structures
It macro-wraps `bcopy` and `bzero` and redirects `explicit_bzero` through the shared SSP wrapper mechanism when visible.

## Control flow
All behavior is gated by `__SSP_FORTIFY_LEVEL > 0`, with additional BSD/POSIX visibility checks for legacy names.

## Dependencies
It includes `<ssp/ssp.h>` and uses helper functions from the fortified string layer such as `__memmove_ichk` and `__memset_ichk`.

## Integration points
`strings.h` includes this file when fortify is enabled, extending object-size checks to legacy APIs.

## Risks
Legacy argument order for `bcopy(src, dst, len)` differs from `memcpy`, so wrapper mistakes can silently reverse copy direction. `explicit_bzero` must not be optimized away by the compiler.

## Test/build signals
Fortify tests should cover `bcopy`, `bzero`, and `explicit_bzero` with known destination sizes and verify legacy semantics are preserved.
