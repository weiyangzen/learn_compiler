# Research: sources/valgrind/massif/tests/new-cpp.cpp

## Purpose
This fixture verifies Massif's default handling of ordinary C++ `new`, nothrow `new`, array `new[]`, and matching deletes.

## Important APIs and Data Structures
- Uses `<new>` and C++ allocation operators.
- Defines struct `s` containing `int array[1000]` to create larger object allocations.

## Control Flow
- `main` allocates one `s` with throwing `new`, one `s` with nothrow `new`, and two 2000-byte char arrays with throwing and nothrow array new.
- It deletes all four allocations with matching delete forms.

## Dependencies
- Depends on C++ runtime allocation support.
- Test makefile maps target `new_cpp` to `new-cpp.cpp`.

## Integration Points
- Exercises Massif's replacement hooks for `__builtin_new`, `__builtin_vec_new`, and delete variants, plus default allocation-function filtering names.

## Risks
- C++ ABI symbol names differ by platform and word size; expected output and filters normalize some differences.
- Optimizers must not remove observable allocation/deallocation calls.

## Test/Build Signals
- Passing output shows expected C++ allocation contexts and a return to zero live heap after deletes.
