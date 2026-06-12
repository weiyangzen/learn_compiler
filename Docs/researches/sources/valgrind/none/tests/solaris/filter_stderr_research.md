# Research: sources/valgrind/none/tests/solaris/filter_stderr

## Purpose
Delegates Solaris subdirectory stderr filtering to the parent none-tests filter.

## Important APIs/Data Structures
The only API is shell execution of `../filter_stderr`.

## Control Flow
The script runs the parent filter with no additional transformations.

## Dependencies
Depends on the parent `filter_stderr` script and a POSIX shell.

## Integration Points
This is the shared normalization hook for Solaris tests in this directory.

## Risks
It is intentionally thin; any missing executable bit or relative-directory mismatch breaks all dependent Solaris stderr comparisons.

## Test/Build Signals
Build signal is not compilation but script distribution/execution through the test harness.
