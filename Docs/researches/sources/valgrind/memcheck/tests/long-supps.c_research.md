# Research: sources/valgrind/memcheck/tests/long-supps.c

## Purpose
Regression test for suppression matching when function names exceed the historical fixed-size name buffer.

## Important APIs/data structures
Defines macro `F1000` as an extremely long function name. Uses `malloc` and an intentional heap overrun through `x[1]`.

## Control flow
`main` calls the long-named function, which allocates one `int` and writes the second `int`, triggering an invalid write at a long symbol name.

## Dependencies
Depends on compiler support for very long C identifiers and Memcheck suppression matching.

## Integration points
Connects Memcheck error reporting and suppression lookup with symbol demangling/name storage.

## Risks
Compiler or object format limits on symbol length could affect portability. The allocated block is intentionally leaked after the overrun.

## Test/build signals
Expected Memcheck behavior is an invalid write that can be matched by a suppression containing the full long function name.
