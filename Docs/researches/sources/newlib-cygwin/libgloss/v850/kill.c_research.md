# Research: sources/newlib-cygwin/libgloss/v850/kill.c

## Purpose

`kill.c` maps V850 `_kill` onto monitor exit rather than implementing signals.

## Important APIs/Data Structures

- Entry point: `_kill(pid_t pid, int sig)`.
- Calls `TRAP0(SYS_exit, 0xdead0000 | sig, 0, 0)`.
- Includes `<reent.h>` for newlib process typing context.

## Control Flow

`_kill` ignores `pid`, combines the signal with a diagnostic high word, and exits through the same trap path used by `_exit`.

## Dependencies

It depends on `sys/syscall.h` and `trap.S` for the `SYS_exit` dispatch.

## Integration Points

This satisfies newlib's low-level signal termination hook in a single-process V850 simulator environment.

## Risks

There is no permission checking or signal delivery. Any `_kill` call terminates the program if the monitor honors `SYS_exit`.

## Test/Build Signals

A runtime test can call `_kill(_getpid(), sig)` under the simulator and verify the encoded exit status observed by the host.
