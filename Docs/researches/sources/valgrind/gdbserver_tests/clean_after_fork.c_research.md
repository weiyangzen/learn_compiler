# Research: sources/valgrind/gdbserver_tests/clean_after_fork.c

## Purpose
Small fork/wait fixture checking that child process cleanup after fork leaves the parent's memory state and output deterministic under gdbserver tests.

## Important APIs/Data Structures
Uses `fork`, `waitpid`, `errno`, `perror`, and `exit`. The local integer `mem` is the observable state.

## Control Flow
The process forks. The child burns CPU in a compiler-barrier loop and exits based on `mem`. The parent waits robustly through `EINTR`, stores the child status in `mem`, and prints `mem is zero` if the status is zero.

## Dependencies
Depends on POSIX process APIs and a working C runtime. It is built by the gdbserver tests makefile.

## Integration Points
Used by `mcclean_after_fork` gdbserver tests and expected stderr/stdout files to validate behavior around forked inferiors.

## Risks
`waitpid` status is assigned directly to `mem`; this relies on zero exit encoding being zero. Non-POSIX platforms or altered child exit logic could change the printed result.

## Test/Build Signals
Expected signal is successful fork/wait and stdout containing `mem is zero`.
