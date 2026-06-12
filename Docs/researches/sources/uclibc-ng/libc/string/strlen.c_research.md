# Research: sources/uclibc-ng/libc/string/strlen.c

## Purpose
returns the number of bytes before the first NUL terminator.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `Wstrlen`.
- Key macros/constants defined here include: `Wstrlen`.
- Direct include/build inputs visible in the file: `_string.h`.

## Control Flow
- scans forward until a terminator is found or, for bounded forms, until the maximum count is exhausted

## Dependencies
- Direct includes or make includes: `_string.h`.
- Local code calls or references helper APIs such as `libc_hidden_weak`.

## Integration Points
- Builds into the generic libc string/wide-string object set and supplies symbols expected by `<string.h>` or `<wchar.h>` callers.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.
- Bounded variants must preserve exact terminator, padding, and return-length semantics because callers use those edge cases for truncation detection.

## Test/Build Signals
- Build signal: compile the libc string object set with the relevant configuration and confirm aliases/hidden symbols resolve at link time.
- Test signal: exercise `strlen` against empty strings, terminator boundaries, non-matching data, and exact-size buffers where applicable.

