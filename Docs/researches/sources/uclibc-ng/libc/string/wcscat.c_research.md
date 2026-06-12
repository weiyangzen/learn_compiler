# Research: sources/uclibc-ng/libc/string/wcscat.c

## Purpose
appends one NUL-terminated wide string to another.

## Important APIs/Data Structures
- Key macros/constants defined here include: `WANT_WIDE`.
- Direct include/build inputs visible in the file: `strcat.c`.

## Control Flow
- first locates the destination end or source length, then copies only the permitted suffix and writes terminators according to the API contract

## Dependencies
- Direct includes or make includes: `strcat.c`.

## Integration Points
- Builds into the generic libc string/wide-string object set and supplies symbols expected by `<string.h>` or `<wchar.h>` callers.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.

## Test/Build Signals
- Build signal: compile the libc string object set with the relevant configuration and confirm aliases/hidden symbols resolve at link time.
- Test signal: exercise `wcscat` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.
- Wide-character tests should include zero-length input, embedded terminators before the bound, and non-ASCII `wchar_t` values where comparison or case folding is involved.

