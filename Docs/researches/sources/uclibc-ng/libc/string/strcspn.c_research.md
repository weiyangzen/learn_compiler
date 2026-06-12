# Research: sources/uclibc-ng/libc/string/strcspn.c

## Purpose
computes the initial byte-string segment containing none of the reject bytes.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `Wstrcspn`, `strcspn`.
- Key macros/constants defined here include: `Wstrcspn`.
- Direct include/build inputs visible in the file: `_string.h`.

## Control Flow
- uses nested membership tests against the accept or reject set to decide where the initial segment ends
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
- Test signal: exercise `strcspn` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

