# Research: sources/valgrind/massif/tests/overloaded-new.cpp

## Purpose
This fixture tests Massif behavior when C++ allocation operators are overloaded, including aligned and nothrow variants.

## Important APIs and Data Structures
- Defines overloaded `operator new`, `operator new[]`, aligned `operator new`, aligned array `operator new[]`, and nothrow aligned forms.
- Defines matching delete and aligned delete operators.
- Uses `std::align_val_t` and C++17.

## Control Flow
- Overloaded allocation functions return fixed fake pointer values and do not allocate memory.
- `main` uses ordinary new expressions and direct calls to aligned allocation operators, then calls matching deletes.

## Dependencies
- Requires C++17 aligned allocation support and compiler support for the declared exception specifications.
- Build is conditional on `HAVE_ALIGNED_CXX_ALLOC`.

## Integration Points
- Validates Massif's default allocation-function filtering does not incorrectly count non-allocating overloaded operators as heap allocations.
- Exercises name filtering for aligned C++ allocation signatures.

## Risks
- Returning fake non-null pointers is intentionally abnormal; real dereference would be invalid, but this test only deletes/passes them.
- ABI and compiler spelling differences are significant, hence dedicated makefile flags and output filters.

## Test/Build Signals
- Passing output shows the expected treatment of overloaded operators and aligned variants without bogus heap accounting.
