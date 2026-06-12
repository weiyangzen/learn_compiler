# Research: sources/valgrind/none/tests/track_bad.c

## Purpose
Intentionally performs writes and closes on invalid or stale file descriptors to exercise Valgrind fd tracking diagnostics.

## Important APIs/Data Structures
`dup`, `write`, `close`, `open`, and the `DO` macro from `fdleak.h` are central.

## Control Flow
The test duplicates stderr, writes successfully, closes it, writes through the closed fd, writes to never-created and negative fds, closes stale/negative fds, then opens `/dev/null` through the fd-leak helper.

## Dependencies
Depends on `fdleak.h`, `/dev/null`, and POSIX fd syscalls.

## Integration Points
Integrates with fd leak/bad-fd tracking tests and expected diagnostics.

## Risks
All bad operations are intentional; native return values are ignored. The test assumes fd 10 was never created in the process.

## Test/Build Signals
Expected output includes the initial `bad` write and Valgrind diagnostics for invalid fd use and leaked `/dev/null` depending on harness options.
