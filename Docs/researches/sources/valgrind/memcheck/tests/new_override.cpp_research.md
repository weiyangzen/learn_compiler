# Research: sources/valgrind/memcheck/tests/new_override.cpp

## Purpose
Checks Memcheck behavior when a program overrides array `operator new[]`.

## Important APIs/data structures
Defines class `Test`, custom global `operator new[](size_t)` that calls `malloc`, prints `Here.`, and fills the allocation with `0xFF`.

## Control flow
The program allocates `new Test[2]`, then reads field `a` from both elements and increments a volatile counter if nonzero.

## Dependencies
Requires C++ runtime support for replacing global `operator new[]`.

## Integration points
Exercises Memcheck's handling of user-defined allocation operators and initializedness of memory filled inside the override.

## Risks
The custom operator does not define a matching custom delete and the allocated array is not freed. Constructor behavior for the simple class leaves fields as supplied by the raw allocator.

## Test/build signals
Expected stdout includes `Here.`. Memcheck should not treat the explicitly filled bytes as uninitialized when fields are read.
