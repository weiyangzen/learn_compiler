# Research: sources/newlib-cygwin/libgloss/v850/_exit.c

## Purpose

This file implements V850 process termination for libgloss and runs static destructors before asking the simulator monitor to exit.

## Important APIs/Data Structures

- `_exit(int n)` is the noreturn-style termination entry.
- `_do_dtors()` walks `__dtors` through `__dtors_end` using a static cursor.
- `TRAP0(SYS_exit, n, 0, 0)` dispatches the final monitor call.

## Control Flow

`_exit` first invokes `_do_dtors()`. The destructor loop advances a static pointer before each call so nested exit attempts continue rather than restarting. After destructors run, `_exit` performs the `SYS_exit` trap and does not provide a local fallback loop.

## Dependencies

It depends on `sys/syscall.h`, `trap.S`/`___trap0`, and linker-provided `__dtors` and `__dtors_end` arrays.

## Integration Points

`crt0.S` calls `_exit` after `_main` returns, and `crt1.c` provides the matching constructor handling via `__main()`.

## Risks

Destructors normally belong earlier in `exit` before file closure; this file acknowledges it is a fallback. If the monitor returns from `SYS_exit`, control falls through from a function expected not to return.

## Test/Build Signals

Link tests should verify `__dtors` symbols resolve and `_exit` is pulled into `libsim.a`. Runtime checks should confirm destructors execute once and the simulator receives the requested status.
