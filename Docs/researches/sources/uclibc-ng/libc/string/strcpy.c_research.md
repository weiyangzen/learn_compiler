# Research: sources/uclibc-ng/libc/string/strcpy.c

## Purpose
copies a NUL-terminated byte string into a destination buffer.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `Wstrcpy`, `strcpy`.
- Key macros/constants defined here include: `Wstrcpy`.
- Direct include/build inputs visible in the file: `_string.h`.

## Control Flow
- copies from source to destination in sequence, with bounded variants applying their size limit and any required terminator padding
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `_string.h`.

## Integration Points
- Builds into the generic libc string/wide-string object set and supplies symbols expected by `<string.h>` or `<wchar.h>` callers.
- Alias and hidden-symbol annotations connect the public ABI name with libc-internal call sites and compatibility names.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.

## Test/Build Signals
- Build signal: compile the libc string object set with the relevant configuration and confirm aliases/hidden symbols resolve at link time.
- Test signal: exercise `strcpy` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

