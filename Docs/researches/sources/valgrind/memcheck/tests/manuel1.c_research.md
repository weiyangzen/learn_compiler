# Research: sources/valgrind/memcheck/tests/manuel1.c

## Purpose
Minimal test for an undefined stack variable used in a conditional branch.

## Important APIs/data structures
Uses an uninitialized local `int x` and `printf`.

## Control flow
The program compares uninitialized `x` against a constant and prints one of two deterministic-looking messages depending on the undefined value.

## Dependencies
Depends only on standard C.

## Integration points
Targets Memcheck's "conditional jump depends on uninitialised value" diagnostic.

## Risks
Compiler optimization can alter handling of uninitialized reads; test harness compiler flags must preserve the intended load.

## Test/build signals
Under Memcheck, the conditional should produce an uninitialized-value warning before printing either `x = 99` or `x = 88`.
