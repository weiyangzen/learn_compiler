# Research: sources/valgrind/gdbserver_tests/send_signal

## Purpose
Asynchronous helper that sends a chosen signal to the Valgrind process after optional guard and delay conditions.

## Important APIs/Data Structures
Arguments are signal, vgdb prefix, sleep delay, and optional guard command. It discovers the Valgrind PID using `./vgdb -l $PREFIX`, `awk`, and `sed`, then backgrounds a waiter/killer subshell.

## Control Flow
The script parses arguments, defaults the guard command to `true`, finds the Valgrind PID, errors if none is found, then starts a background loop that runs the guard command once per second until success, sleeps for the requested delay, prints `sending signal`, and runs `kill -s`.

## Dependencies
Depends on POSIX shell, local `vgdb`, `awk`, `sed`, `sleep`, `kill`, and write access to `garbage.filtered.out` for guard output.

## Integration Points
Used by gdbserver tests that need to inject process signals at a controlled time relative to vgdb/GDB state.

## Risks
PID parsing depends on `vgdb -l` output. The guard command is executed through shell expansion from arguments, so callers must pass it carefully. Background execution can outlive a failed test if PID discovery or timing is wrong.

## Test/Build Signals
Expected behavior is a background signal delivery to the correct Valgrind process after the guard succeeds.
