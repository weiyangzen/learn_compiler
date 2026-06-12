# Research: sources/valgrind/helgrind/tests/hg02_deadlock.c

## Purpose
This simple negative test creates an inconsistent mutex acquisition order so Helgrind can report a possible deadlock.

## Important APIs/Data Structures
The test has two static mutexes, `m1` and `m2`. Thread `t1()` locks `m1` then `m2`; thread `t2()` locks `m2` then `m1`.

## Control Flow
`main()` pre-locks `m1` once to suppress unrelated startup noise, starts both threads, and joins them. Each thread completes its two-lock sequence and unlocks both mutexes.

## Dependencies
It depends on pthread mutex APIs.

## Integration Points
It exercises Helgrind's lock-order acquisition graph and expected deadlock diagnostics.

## Risks
The program may or may not deadlock in an actual scheduler, but the intended signal is a potential lock-order cycle, not necessarily a hang.

## Test/Build Signals
Expected stderr includes a lock-order violation involving `m1` and `m2`.
