# Research: sources/valgrind/memcheck/tests/mismatches.cpp

## Purpose
Tests Memcheck detection of mismatched C and C++ allocation/deallocation APIs.

## Important APIs/data structures
Uses `malloc`, `free`, scalar `new`, array `new[]`, scalar `delete`, and array `delete[]`.

## Control flow
The program runs three groups: malloc memory freed with delete/delete[]/free, new[] memory freed with delete/free/delete[], and scalar new memory freed with delete[]/free/delete.

## Dependencies
Requires C++ runtime allocation operators and libc `malloc`.

## Integration points
Exercises Memcheck's allocation-origin metadata that distinguishes malloc, new, and new[] families.

## Risks
Some C++ runtimes use sized delete, so comments allow one or two diagnostics for selected mismatches.

## Test/build signals
Memcheck should warn for mismatched deallocations and stay silent for correctly paired frees/deletes.
