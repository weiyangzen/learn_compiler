# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/forker.c

## Purpose
Implements LTP helpers for backgrounding the current process and creating multiple forked copies for concurrency tests.

## Important APIs/data structures
Defines globals `Forker_pids[FORKER_MAX_PIDS]` and `Forker_npids`, functions `background(char *)` and `forker(int, int, char *)`, and optional `UNIT_TEST` main.

## Control flow
`background` forks; the parent exits and the child returns. `forker` loops from 1 to `ncopies - 1`, creating either all children from the original parent or a one-child-at-a-time chain, and records pids up to the fixed array limit.

## Dependencies
Depends on `<stdio.h>`, `<errno.h>`, `<unistd.h>`, `<string.h>`, `<stdlib.h>`, and `forker.h`.

## Integration points
Built into `libltp.a` for stress tests that need multiple processes, orphaned workers, or pid tracking.

## Risks
Cygwin `fork` can fail under resource or DLL-state pressure, callers can receive partial fork counts, and pid arrays are per-process snapshots after fork.

## Test/build signals
Listed in `libltp_a_SOURCES`; optional `UNIT_TEST` demonstrates backgrounding and both forker modes.
