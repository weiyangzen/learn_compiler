# Research: sources/valgrind/none/tests/syscall-restart1.c

## Purpose
Verifies that a blocking `read` interrupted by a signal without `SA_RESTART` returns `-1` with `EINTR` under Valgrind.

## Important APIs/Data Structures
`pipe`, `fork`, `sigaction`, `kill`, `read`, `write`, `waitpid`, `errno`, and `SIGPIPE` handling are central.

## Control Flow
The child installs a SIGUSR1 handler without `SA_RESTART`, closes the write end, and blocks in `read`. The parent sends SIGUSR1, then writes to the closed pipe and expects `EPIPE`, finally waiting for the child.

## Dependencies
Depends on POSIX signals, fork, pipe semantics, and syscall interruption behavior.

## Integration Points
Targets Valgrind syscall restart and signal-delivery emulation.

## Risks
Timing uses sleeps, so very slow scheduling could be noisy. Failures are printed to stderr but the program returns 0 unless setup fails.

## Test/Build Signals
No output is success. Diagnostics mention unexpected `EINTR` or `EPIPE` behavior.
