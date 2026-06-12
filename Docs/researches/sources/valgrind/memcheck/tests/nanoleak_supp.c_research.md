# Research: sources/valgrind/memcheck/tests/nanoleak_supp.c

## Purpose
Tests runtime addition of suppression files through Valgrind client command-line option changes.

## Important APIs/data structures
Uses `VALGRIND_CLO_CHANGE`, constructs a `--suppressions=...` option string, and creates a reachable heap allocation.

## Control flow
If an argument is supplied, the program formats it as a suppressions option and applies it through `VALGRIND_CLO_CHANGE`. It then allocates 1000 bytes, writes through a volatile pointer, and returns.

## Dependencies
Depends on `../include/valgrind.h`, standard allocation, and a Memcheck run that supports dynamic command-line option changes.

## Integration points
Connects client requests that mutate Valgrind options with leak suppression behavior.

## Risks
The fixed 200-byte option buffer assumes the suppression path is short enough. The allocation is intentionally reachable/leaked.

## Test/build signals
Expected behavior depends on the supplied suppression file; Memcheck should honor the dynamically added suppression option.
