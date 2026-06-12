# Research: sources/newlib-cygwin/libgloss/cr16/kill.c

## Purpose

`kill.c` implements a minimal CR16 `_kill()` hook. It exits the current program when the target PID matches the runtime's fixed pseudo-process ID and otherwise reports success without action.

## Important APIs and Data Structures

- Defines `__MYPID` as `1`.
- Exports `int _kill(int pid, int sig)`.
- Declares `_exit(int)` as `noreturn`.

## Control Flow

If `pid == __MYPID`, `_kill` calls `_exit(sig)`, using the signal value as the exit status argument. For any other `pid`, it returns `0` without sending a signal.

## Dependencies

The file depends on `_exit` being provided by the CR16 runtime and on the same pseudo-process ID convention as `_getpid`. It has no direct host service call.

## Integration Points

This source is archived into `libsim.a` and satisfies libc signal/process termination references. It connects process-like APIs to the CR16 simulator exit path through `_exit`.

## Risks

Returning success for non-self PIDs can hide unsupported signaling. There is no `errno` for invalid PIDs or unsupported signals. Passing a signal as exit status may not preserve conventional signal termination semantics.

## Test and Build Signals

Signals include `_kill(_getpid(), sig)` terminating the simulator program, `_kill(unknown, sig)` returning `0`, and no unresolved `_kill` references when linking libc code.
