# Research: sources/newlib-cygwin/libgloss/xstormy16/isatty.c

## Purpose

`isatty.c` provides the Xstormy16 EVA application implementation of `_isatty` for a serial/debug environment without a normal filesystem.

## Important APIs/Data Structures

- Entry point: `_isatty`.
- Behavior: reports every descriptor as a terminal.
- Includes `glue.h` and, where needed, `<errno.h>` or `<sys/stat.h>`.

## Control Flow

The function performs a fixed local action and returns immediately; it does not issue the simulator syscall instruction used by `syscalls.S`.

## Dependencies

It depends on the common libgloss glue definitions and the EVA app runtime supplied by `eva_app.c`.

## Integration Points

`Makefile.inc` includes this file in `libeva_app.a`, not in the simulator syscall archive.

## Risks

The behavior is intentionally minimal and may report success for descriptors that do not exist or fail all filesystem paths with a generic error.

## Test/Build Signals

Runtime tests should call the API from an EVA-linked program and verify the documented return value and errno/exit behavior.
