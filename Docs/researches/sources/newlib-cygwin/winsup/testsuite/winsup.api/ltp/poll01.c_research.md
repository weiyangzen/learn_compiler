# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/poll01.c

## Purpose
Verifies `poll(2)` readiness on valid pipe descriptors for both write readiness and read readiness after data is written.

## Important APIs/Data Structures
Uses global `fildes[2]` and `struct pollfd fds[1]`. `setup()` initializes `fds[0]` with the pipe write descriptor and `POLLOUT`; the child switches it to the read descriptor with `POLLIN`.

## Control Flow
The parent polls for write readiness, writes `Testing` to the pipe, forks, and waits. The child closes the write end, polls for readable data, reads the pipe, compares the payload, and exits with success or failure.

## Dependencies
Depends on `pipe`, `poll`, `write`, `fork`, `close`, `read`, `memcmp`, `wait`, `sys/poll.h`, and LTP fork handling.

## Integration Points
Integrates polling semantics with pipe IPC in the winsup LTP tests and reports child outcome through the parent.

## Risks
The first `poll()` with timeout `-1` can block indefinitely if write readiness is broken. Cleanup only closes the read end explicitly, relying on process exit for other descriptors.

## Test/Build Signals
Expected pass output is `Functionality of poll() successful`. Build requires `struct pollfd`, `POLLIN`, and `POLLOUT`.
