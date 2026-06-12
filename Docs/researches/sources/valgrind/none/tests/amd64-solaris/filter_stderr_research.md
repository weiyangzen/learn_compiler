# Research: sources/valgrind/none/tests/amd64-solaris/filter_stderr

## Purpose
Delegates AMD64 Solaris stderr filtering to the parent directory's common filter.

## Important APIs/Data Structures
The script is a two-line shell wrapper executing `../filter_stderr`.

## Control Flow
All stdin/stdout behavior is inherited from the parent filter. This wrapper only provides a platform-local script name for `.vgtest` references.

## Dependencies
Depends on `/bin/sh` and the existence/executability of `../filter_stderr` relative to the test run directory.

## Integration Points
Distributed by `amd64-solaris/Makefile.am` and used by Solaris AMD64 tests that need the common Nulgrind stderr filtering behavior.

## Risks
The wrapper is sensitive to working directory and relative path layout. Changes in the parent filter affect this platform without local review.

## Test/Build Signals
Successful use produces the same normalized stderr as `../filter_stderr`. A missing parent filter yields shell errors in test output.
