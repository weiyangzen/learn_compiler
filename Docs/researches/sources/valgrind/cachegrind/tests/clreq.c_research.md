# Research: sources/valgrind/cachegrind/tests/clreq.c

## Purpose
This regression test ensures Cachegrind tolerates Valgrind client requests. It covers a bug where Cachegrind failed when a client program used client request macros.

## Important APIs/Data Structures
The file includes `../../include/valgrind.h` and returns `RUNNING_ON_VALGRIND` from `main`.

## Control Flow
`main` evaluates the client request macro and returns its result. Under Valgrind, this exercises the request path in the tool.

## Dependencies
It depends on Valgrind's public client request header and the Cachegrind test harness.

## Integration Points
`Makefile.am` builds it as `clreq`; `clreq.vgtest` runs it under Cachegrind.

## Risks
The result code differs under and outside Valgrind, so the harness must account for Valgrind execution. Header path changes can break the include.

## Test/Build Signals
Passing `clreq.vgtest` indicates client requests do not crash Cachegrind.
