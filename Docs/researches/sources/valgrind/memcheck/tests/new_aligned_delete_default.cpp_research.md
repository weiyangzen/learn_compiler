# Research: sources/valgrind/memcheck/tests/new_aligned_delete_default.cpp

## Purpose
Tests that aligned C++17 allocation forms can be deallocated with the default delete forms without false Memcheck mismatch reports.

## Important APIs/data structures
Uses `operator new`, `operator new[]`, `operator delete`, `operator delete[]`, `std::align_val_t`, and `std::nothrow_t`.

## Control flow
Allocates scalar and array blocks with 256-byte alignment, both throwing and nothrow forms, then deallocates with the corresponding default scalar or array delete.

## Dependencies
Requires C++17 aligned allocation support.

## Integration points
Exercises Memcheck's C++ allocation-family tracking for aligned allocation overloads.

## Risks
Compiler and standard library support for aligned operator overloads must be enabled by build flags.

## Test/build signals
Memcheck should not report allocation/deallocation mismatch for these paired forms.
