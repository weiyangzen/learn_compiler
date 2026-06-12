# Research: sources/uclibc-ng/libc/string/strnlen.c

## Purpose
measures a byte string up to a caller-supplied maximum length.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `Wstrnlen`.
- Key macros/constants defined here include: `Wstrnlen`.
- Direct include/build inputs visible in the file: `_string.h`.

## Control Flow
- scans forward until a terminator is found or, for bounded forms, until the maximum count is exhausted
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `_string.h`.

## Integration Points
- Builds into the generic libc string/wide-string object set and supplies symbols expected by `<string.h>` or `<wchar.h>` callers.
- Alias and hidden-symbol annotations connect the public ABI name with libc-internal call sites and compatibility names.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.
- Bounded variants must preserve exact terminator, padding, and return-length semantics because callers use those edge cases for truncation detection.

## Test/Build Signals
- Build signal: compile the libc string object set with the relevant configuration and confirm aliases/hidden symbols resolve at link time.
- Test signal: exercise `strnlen` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

