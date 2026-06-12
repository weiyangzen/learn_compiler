# Research: sources/valgrind/memcheck/tests/new_delete_mismatch_size.cpp

## Purpose
Tests Memcheck diagnostics for sized delete calls where the supplied size does not match the allocation size.

## Important APIs/data structures
Uses scalar and array `operator new`, aligned `operator new`, sized `operator delete`, `std::align_val_t`, and size variables `size` and `badsize`.

## Control flow
Allocates 32-byte scalar, array, aligned scalar, and aligned array blocks, then deletes each with size 33 while preserving the correct family/alignment shape.

## Dependencies
Requires C++ sized deallocation and aligned allocation support. Includes Valgrind header though no client request is used.

## Integration points
Connects C++ runtime sized delete overloads with Memcheck's allocation-size metadata.

## Risks
Availability of sized delete overloads depends on compiler flags and ABI. The test intentionally avoids freeing with the exact size.

## Test/build signals
Memcheck should report mismatched delete size diagnostics for each bad-size deallocation.
