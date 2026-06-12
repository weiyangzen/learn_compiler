# Research: sources/uclibc-ng/libc/string/strcasestr.c

## Purpose
searches for a substring in a byte string without case sensitivity.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `strcasestr`.
- Direct include/build inputs visible in the file: `_string.h`, `ctype.h`.

## Control Flow
- searches candidate start positions and validates the needle against each candidate until it finds a full match or reaches the terminator
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `_string.h`, `ctype.h`.
- Local code calls or references helper APIs such as `tolower`.

## Integration Points
- Builds into the generic libc string/wide-string object set and supplies symbols expected by `<string.h>` or `<wchar.h>` callers.
- Alias and hidden-symbol annotations connect the public ABI name with libc-internal call sites and compatibility names.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.
- Locale and character-conversion behavior must stay consistent with the rest of uClibc-ng even where the implementation is intentionally minimal.

## Test/Build Signals
- Build signal: compile the libc string object set with the relevant configuration and confirm aliases/hidden symbols resolve at link time.
- Test signal: exercise `strcasestr` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

