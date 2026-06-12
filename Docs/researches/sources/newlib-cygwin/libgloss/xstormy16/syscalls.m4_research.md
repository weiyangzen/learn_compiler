# Research: sources/newlib-cygwin/libgloss/xstormy16/syscalls.m4

## Purpose

This m4 source generates the repetitive Xstormy16 simulator syscall wrappers found in `syscalls.S`.

## Important APIs/Data Structures

- Macro `syscall(name)` emits a global `_<name>` wrapper using `SYS_name`.
- Generates wrappers for exit, file, process, time, and metadata calls.
- Emits shared `syscall_error` code.

## Control Flow

When processed by m4, each `syscall(...)` invocation expands into assembly that loads the syscall number, executes the simulator trap halfword, branches on error, and returns.

## Dependencies

It depends on m4 preprocessing and `<syscall.h>` constants.

## Integration Points

It is the maintainable source template for `syscalls.S`; changes should be regenerated rather than edited divergently.

## Risks

The checked-in `syscalls.S` error path preserves `r2`, while this template's visible error path only saves `r0`; divergence can matter if regenerated.

## Test/Build Signals

Build validation should compare regenerated assembly against `syscalls.S` and run simulator syscall smoke tests.
