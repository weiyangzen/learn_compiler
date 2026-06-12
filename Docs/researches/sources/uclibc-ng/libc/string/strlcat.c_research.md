# Research: sources/uclibc-ng/libc/string/strlcat.c

## Purpose
appends with destination-size awareness and reports the length it tried to build.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `strlcat`.
- Direct include/build inputs visible in the file: `_string.h`.

## Control Flow
- first locates the destination end or source length, then copies only the permitted suffix and writes terminators according to the API contract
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
- Test signal: exercise `strlcat` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

