# Research: sources/valgrind/none/tests/use_after_close.c

## Purpose
A simpler bad-fd regression that performs writes and closes after a descriptor has been closed.

## Important APIs/Data Structures
`dup`, `write`, and `close` are the relevant APIs.

## Control Flow
The test duplicates stderr, writes once, closes it, writes through the closed fd, writes to fd 10 and fd -7, then closes stale and negative descriptors.

## Dependencies
Depends on POSIX fd syscalls.

## Integration Points
Integrates with fd misuse diagnostics without the fd-leak helper used by `track_bad.c`.

## Risks
All invalid operations are intentional and return values are ignored. It assumes fd 10 has not been opened by the harness.

## Test/Build Signals
Expected signal is Valgrind bad-fd diagnostics plus the initial `bad` stderr write.
