# Research: sources/valgrind/memcheck/tests/mips32/filter_stderr

## Purpose
Provides the MIPS32 stderr filtering hook for local test expected-output normalization.

## Important APIs/data structures
Shell script using `../filter_stderr "$@"`.

## Control flow
Delegates all arguments and stdin/stdout behavior to the parent directory's `filter_stderr`.

## Dependencies
Depends on `/bin/sh` and the shared `../filter_stderr` script.

## Integration points
Integrates MIPS32 tests with the common Memcheck output filtering pipeline.

## Risks
Any change in the parent filter affects this architecture-specific expected output.

## Test/build signals
The script should be executable and produce the same filtered stderr as the shared filter.
