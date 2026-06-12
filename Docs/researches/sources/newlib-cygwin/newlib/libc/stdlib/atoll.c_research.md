# Research: sources/newlib-cygwin/newlib/libc/stdlib/atoll.c

## Purpose
`atoll.c` implements decimal string-to-long-long conversion and the reentrant `_atoll_r` variant.

## Important APIs/Data Structures
`atoll(const char *str)` returns `strtoll(str, NULL, 10)` outside `_REENT_ONLY`; `_atoll_r(struct _reent *, const char *)` returns `_strtoll_r(ptr, str, NULL, 10)`.

## Control Flow
The wrappers pass the input string to the base-10 long-long conversion functions, discard end-pointer information, and return the converted value.

## Dependencies
It depends on `stdlib.h`, `stddef.h`, `strtoll`, `_strtoll_r`, `_REENT_ONLY`, and `struct _reent`.

## Integration Points
It exposes the C99/POSIX `atoll` API using the same parser as `strtoll`.

## Risks
No end pointer means no direct invalid-input diagnostics. Range and `errno` behavior are inherited from `strtoll`/`_strtoll_r`.

## Test/Build Signals
Tests should compare wrapper results to `strtoll` for minimum/maximum long long values, invalid strings, signs, and whitespace.
