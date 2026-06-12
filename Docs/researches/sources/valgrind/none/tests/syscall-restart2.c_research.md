# Research: sources/valgrind/none/tests/syscall-restart2.c

## Purpose
Verifies that a blocking `read` interrupted by a signal with `SA_RESTART` resumes and receives data.

## Important APIs/Data Structures
`pipe`, `fork`, `sigaction` with `SA_RESTART`, `kill`, `read`, `write`, and `waitpid` are the key APIs.

## Control Flow
The child installs a restartable SIGUSR1 handler and blocks in `read`. The parent sends the signal, waits briefly, writes `x`, and waits for child completion. The child checks that `read` returned one byte `x`.

## Dependencies
Depends on POSIX restart semantics for slow syscalls.

## Integration Points
Complements `syscall-restart1.c` by checking the restart path in Valgrind signal/syscall handling.

## Risks
Sleep-based coordination can be fragile. Like the first test, child-side mismatches only print diagnostics.

## Test/Build Signals
Success is no output and exit 0 after the child consumes the byte.
