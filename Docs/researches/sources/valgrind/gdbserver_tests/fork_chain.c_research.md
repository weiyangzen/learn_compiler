# Research: sources/valgrind/gdbserver_tests/fork_chain.c

## Purpose
Recursive fork-chain fixture for gdbserver tests involving non-linear process creation.

## Important APIs/Data Structures
Function `fork_chain(int level)` recursively forks until level zero. It uses `fork`, `waitpid`, `errno`, `perror`, `printf`, and `fflush`.

## Control Flow
At each level, the process prints and flushes the level, forks, recurses in the child when level remains positive, and waits for the child in the parent while tolerating `EINTR`. `main` starts at level 15.

## Dependencies
Depends on POSIX process APIs and stdio.

## Integration Points
Used by `nlfork_chain` gdbserver tests and expected outputs to validate debugger/server behavior across repeated forks.

## Risks
Fork-heavy tests can be sensitive to system process limits and test timeouts. Output ordering is controlled by parent waits and flushes, but debugger interaction may still affect timing.

## Test/Build Signals
Expected stdout prints descending fork levels and exits cleanly without wait errors.
