# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/select03.c

## Purpose
Exercises `select()` on a named pipe (FIFO) opened read/write with short timeouts.

## Important APIs/Data Structures
Uses `FILENAME="select03"`, `Fd`, saved and active `fd_set` read/write sets, and `struct timeval timeout`.

## Control Flow
`setup()` creates a FIFO with `mkfifo()`, opens it `O_RDWR`, and records the descriptor in both saved read and write sets. Each loop computes a timeout, copies saved sets, calls `select(5, ...)`, and reports pass when no error occurs.

## Dependencies
Depends on `mkfifo`, `open`, `select`, `FD_ZERO`, `FD_SET`, `timeval`, temporary directories, and the LTP harness.

## Integration Points
Extends select coverage from regular files and anonymous pipes to FIFO filesystem objects in the winsup LTP suite.

## Risks
Opening the FIFO `O_RDWR` avoids blocking but may differ from one-direction FIFO use. The hard-coded `nfds=5` assumes the descriptor number is below 5.

## Test/Build Signals
Pass output reports successful `select()` with the computed timeout. Build requires FIFO and select support.
