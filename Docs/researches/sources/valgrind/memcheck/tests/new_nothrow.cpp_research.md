# Research: sources/valgrind/memcheck/tests/new_nothrow.cpp

## Purpose
Regression test ensuring Valgrind overrides C++ nothrow allocation forms consistently with delete.

## Important APIs/data structures
Uses `new (std::nothrow) int`, `new (std::nothrow) int[5]`, scalar `delete`, and array `delete[]`.

## Control flow
Allocates one scalar int and one int array with nothrow new, then frees them with matching delete forms.

## Dependencies
Requires C++ standard library `<new>`.

## Integration points
Targets Memcheck's allocation-family tracking for nothrow `operator new` overloads that may internally call malloc.

## Risks
If Valgrind fails to intercept nothrow operators, it can misclassify the allocation and emit bogus mismatch errors.

## Test/build signals
A correct Memcheck run should produce no mismatch warnings for these allocations.
