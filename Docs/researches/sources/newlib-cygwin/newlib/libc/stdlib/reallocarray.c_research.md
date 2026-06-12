# Research: sources/newlib-cygwin/newlib/libc/stdlib/reallocarray.c

## Purpose
Implements OpenBSD-style `reallocarray`, adding checked multiplication before resizing an array allocation.

## Important APIs/Data Structures
Exports `reallocarray(void *optr, size_t nmemb, size_t size)`. Uses `__builtin_mul_overflow` into a `ptrdiff_t bytes` temporary.

## Control Flow
The function multiplies `nmemb * size`; overflow sets `errno = ENOMEM` and returns `NULL`. Otherwise it calls `realloc(optr, bytes)`.

## Dependencies
Includes `<sys/cdefs.h>`, `<sys/types.h>`, `<errno.h>`, `<stdint.h>`, and `<stdlib.h>`.

## Integration Points
Layered directly above `realloc`, so allocator semantics are inherited after the overflow guard.

## Risks
The destination type is `ptrdiff_t`, not `size_t`, so very large products beyond signed pointer difference range are rejected. Availability of `__builtin_mul_overflow` is a compiler requirement.

## Test/Build Signals
Tests should cover zero counts, normal multiplication, overflow near `SIZE_MAX`, and that `optr` is not freed on overflow.
