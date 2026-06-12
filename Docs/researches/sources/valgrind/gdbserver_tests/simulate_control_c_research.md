# Research: sources/valgrind/gdbserver_tests/simulate_control_c

## Purpose
Helper script that simulates a Control-C event by sending `SIGUSR1` to a running `vgdb` process.

## Important APIs/Data Structures
Arguments are vgdb prefix, sleep delay, and optional guard command. It finds the vgdb PID using `./vgdb -D $PREFIX` and an `awk` match on `vgdb pid`.

## Control Flow
The script parses arguments, defaults guard command to `true`, discovers the vgdb PID, errors if missing, then backgrounds a loop that waits for guard success, sleeps, and sends `USR1` to vgdb.

## Dependencies
Depends on POSIX shell, local `vgdb`, `awk`, `sleep`, `kill`, and `garbage.filtered.out`.

## Integration Points
Used by gdbserver control-C tests to coordinate interrupt simulation with expected debugger/server state.

## Risks
The PID parser is tightly coupled to `vgdb -D` output. Background timing can be flaky if the guard condition is too broad or too late.

## Test/Build Signals
Passing behavior is successful delivery of `SIGUSR1` to vgdb and expected interrupt handling in GDB output.
