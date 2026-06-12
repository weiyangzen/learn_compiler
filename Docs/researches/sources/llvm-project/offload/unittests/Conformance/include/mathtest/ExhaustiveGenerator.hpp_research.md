# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/ExhaustiveGenerator.hpp

## Purpose
Input generator that enumerates the Cartesian product of one or more indexed input ranges.

## Important APIs/data structures
Defines `ExhaustiveGenerator<InTypes...>` deriving from `RangeBasedGenerator`; uses `IndexedRange` and overflow-checked input-space size computation.

## Control flow
Maps a flat index to an N-dimensional index tuple, then writes deterministic input values for each buffer offset until the full space is exhausted.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Full spaces can be enormous; constructor asserts if size multiplication overflows. Exhaustive float tests can be long unless range sizes are intentionally bounded.

## Test/build signals
Used by tests such as `AcosfTest.cpp` and float16 tests; correctness is reflected in deterministic test-case counts and coverage.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/ExhaustiveGenerator.hpp` (119 source lines) from work item `group_006395`.
