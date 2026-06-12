# Research: sources/newlib-cygwin/winsup/utils/setmetamode.c

## Purpose

`setmetamode.c` implements a small Cygwin console utility to get or set keyboard Meta key behavior. The two supported modes are `metabit`, where Meta sets the high bit, and `escprefix`, where Meta sends an escape prefix.

## Important APIs and Data Structures

- `longopts` and `opts` define `--help` and `--version`.
- `KDGKBMETA` reads the current keyboard meta mode through `ioctl(0, ...)`.
- `KDSKBMETA` writes a new mode.
- Mode values are `0x03` for `metabit` and `0x04` for `escprefix`.

## Control Flow

With no argument, `main()` calls `ioctl` on standard input to read the current mode and prints `metabit` or `escprefix`. With arguments, it first handles options, then accepts synonyms for each mode, maps them to the numeric mode, and calls `ioctl` to update the console.

## Dependencies

The utility depends on Cygwin console keyboard ioctl support from `cygwin/kd.h`, getopt, and Cygwin version definitions. It assumes standard input is a console device.

## Integration Points

It integrates shell-level configuration with Cygwin terminal/console input handling. The utility is meant to be used interactively or in login scripts where standard input points at the console.

## Risks

The error path is intentionally simple and reports only that stdin is not a console. Because it operates on fd 0, redirection or pipeline use will fail. Option parsing happens only when at least one argument is present; invalid extra arguments fall into the mode parser.

## Test and Build Signals

Build signals include availability of Cygwin keyboard ioctl constants. Runtime signals include correct display of both existing modes, successful mode switches on a real console, and failure when stdin is not a console.
