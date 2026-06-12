# Research: sources/newlib-cygwin/libgloss/nios2/kill.c

## Purpose
Provides a minimal `kill` for a target environment without processes.

## Important APIs/Data Structures
Exports `int kill(int pid, int sig)` and references external `_exit(int)`.

## Control Flow
If `pid == 1`, the function terminates through `_exit(sig)`. For every other pid it returns 0 without setting errno or sending a signal.

## Dependencies
Depends only on a target `_exit` implementation.

## Integration Points
Satisfies newlib/libgloss process-control linkage for applications that may reference `kill` indirectly.

## Risks
Returning success for non-pid-1 requests can hide invalid signal usage. Signal numbers are treated as exit codes for pid 1.

## Test/Build Signals
Build smoke should link programs using `raise`/`kill`-adjacent code. Runtime tests should check that pid 1 exits and other pids are no-ops.
