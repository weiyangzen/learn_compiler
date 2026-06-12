# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/forker.h

## Purpose
Declares helpers for backgrounding and forking multiple copies of a test process.

## Important APIs/data structures
Defines `FORKER_MAX_PIDS`, extern globals `Forker_pids` and `Forker_npids`, and functions `background(char *)` and `forker(int, int, char *)`.

## Control flow
`background` orphans the current process; `forker` creates either sibling children or a fork chain depending on mode.

## Dependencies
Implemented by `libltp/lib/forker.c`; depends on POSIX `fork`, `getpid`, and process exit semantics.

## Integration points
Used by stress and concurrency tests requiring multiple processes.

## Risks
The fixed pid array truncates after 4098 entries, and Cygwin `fork` can fail under resource pressure.

## Test/build signals
Built into `libltp.a`; the implementation includes optional `UNIT_TEST` coverage.
