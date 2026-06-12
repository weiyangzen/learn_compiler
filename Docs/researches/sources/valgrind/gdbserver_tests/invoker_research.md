# Research: sources/valgrind/gdbserver_tests/invoker

## Purpose
Helper script for repeatedly invoking `vgdb` and then killing the Valgrind process.

## Important APIs/Data Structures
The first argument is loop count `LOOPS`; remaining arguments are passed to `./vgdb`. It appends `-c v.kill` to the final invocation.

## Control Flow
The script shifts off the loop count, calls `./vgdb "$@"` until the counter reaches `LOOPS`, then performs one final `./vgdb "$@" -c v.kill`.

## Dependencies
Depends on POSIX shell, `expr`, and a local `vgdb` symlink/executable created by `make_local_links`.

## Integration Points
Used by invocation tests to exercise repeated vgdb connections and controlled server shutdown.

## Risks
No explicit error handling is present; failed intermediate vgdb calls do not stop the loop. Quoting preserves arguments but the final command assumes `v.kill` is accepted.

## Test/Build Signals
Passing behavior is the configured number of vgdb calls followed by a successful kill command.
