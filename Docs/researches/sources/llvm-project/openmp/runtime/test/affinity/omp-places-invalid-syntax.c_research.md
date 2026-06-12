# Research: sources/llvm-project/openmp/runtime/test/affinity/omp-places-invalid-syntax.c

## Purpose
This test verifies that invalid or malformed `OMP_PLACES` values fall back to effective default settings reported by the runtime.

## Important APIs/data structures
The program itself uses `go_parallel` and `get_exit_value` from `omp_testsuite.h`. The test behavior is driven by lit RUN lines using `KMP_SETTINGS=1`, `OMP_PLACES=invalid`, `OMP_PLACES='sockets('`, and `OMP_PLACES='threads()'`, with FileCheck prefixes.

## Control flow
The program runs a generic parallel region to force runtime initialization and setting emission, then returns the test-suite exit value. FileCheck validates the effective settings output for each malformed input.

## Dependencies
It depends on the `affinity` lit feature, `KMP_SETTINGS=1` output, FileCheck, and runtime fallback behavior for invalid places syntax.

## Integration points
This targets environment parsing and settings reporting rather than placement APIs directly. It ensures user-visible diagnostics/effective settings remain stable.

## Risks
The checks depend on textual settings output, so formatting changes can break the test even if semantics remain correct. It does not validate actual thread placement after fallback.

## Test/build signals
Three lit runs must match the expected effective `OMP_PLACES` fallback values: invalid to cores, malformed sockets to sockets, and empty threads parentheses to threads.
