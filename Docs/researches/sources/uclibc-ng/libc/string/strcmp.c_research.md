# Research: sources/uclibc-ng/libc/string/strcmp.c

## Purpose
performs lexicographic comparison of two NUL-terminated byte strings.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `Wstrcmp`, `Wstrcoll`.
- Key macros/constants defined here include: `Wstrcmp`, `Wstrcoll`.
- Direct include/build inputs visible in the file: `_string.h`.

## Control Flow
- compares elements in order, stops on a mismatch, a terminator, or the configured bound, and returns the signed ordering result expected by libc callers
- After the main implementation, alias macros expose compatibility or public symbol names without duplicating the function body.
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
- Test signal: exercise `strcmp` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

