# Research: sources/valgrind/memcheck/tests/match-overrun.c

## Purpose
Checks error matching and reporting for an access inside a very long function name.

## Important APIs/data structures
Defines a very long static function name, uses `VALGRIND_MAKE_MEM_NOACCESS` on a stack `int`, then reads it.

## Control flow
`main` exits with the return value of the long-named function. That function marks local stack storage no-access and immediately reads it through an `int *` cast.

## Dependencies
Depends on `memcheck/memcheck.h`, compiler support for long identifiers, and Valgrind client requests.

## Integration points
Connects Memcheck addressability metadata with suppression or expected-output matching for long symbols.

## Risks
The process exit code is derived from an invalid read, so native behavior is undefined outside Memcheck expectations.

## Test/build signals
Memcheck should report an invalid read from a no-access stack slot and preserve enough symbol name for matching.
