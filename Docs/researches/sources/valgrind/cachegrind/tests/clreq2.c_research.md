# Research: sources/valgrind/cachegrind/tests/clreq2.c

## Purpose
This test exercises Cachegrind-specific client requests for starting and stopping instrumentation, including duplicate start/stop warning paths.

## Important APIs/Data Structures
It includes `../cachegrind.h` and invokes `CACHEGRIND_START_INSTRUMENTATION` and `CACHEGRIND_STOP_INSTRUMENTATION`.

## Control Flow
`main` starts instrumentation, stops it, starts it twice, then stops it twice. Comments identify calls expected to warn when instrumentation is already in the requested state.

## Dependencies
The file depends on Cachegrind's public client request macros and the Valgrind client request mechanism.

## Integration Points
`Makefile.am` builds `clreq2`, and `clreq2a.vgtest`/`clreq2b.vgtest` compare stderr behavior under different instrumentation-start settings.

## Risks
The exact instruction counts are intentionally not asserted because they are unpredictable. Warning text changes must be reflected in expected stderr.

## Test/Build Signals
Passing `clreq2a` and `clreq2b` tests indicate client request state transitions and warning paths still work.
