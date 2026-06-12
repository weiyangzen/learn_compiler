# Research: sources/newlib-cygwin/winsup/cygwin/textmode.c

## Purpose

This file provides a tiny Cygwin premain hook that sets the process default file translation mode to text. It is part of the startup-mode selection mechanism used by linked helper objects.

## Important APIs and Data Structures

- `cygwin_premain0(int argc, char **argv, struct per_process *myself)` is the startup hook invoked before main-program execution.
- External `_fmode` is the process-wide default mode used by the C/newlib file-opening layer.
- `O_BINARY` and `O_TEXT` are the mode bits manipulated by the hook.

## Control Flow

The premain hook ignores all incoming startup parameters. It clears `O_BINARY` from `_fmode` and sets `O_TEXT`, making subsequently opened files default to text mode unless an individual open call or descriptor mode explicitly overrides that behavior.

## Dependencies

- `winlean.h` for lightweight Windows/Cygwin declarations.
- `<sys/fcntl.h>` for `O_BINARY` and `O_TEXT`.
- `<sys/cygwin.h>` for `struct per_process` and premain integration declarations.
- The runtime or C library definition of `_fmode`.

## Integration Points

The function name `cygwin_premain0` is a Cygwin startup integration point. Linking this object into a program selects text-mode defaults for standard file behavior before normal program initialization.

It complements other startup-mode objects, including binary-mode and read-text-mode variants, by changing only the global default mode rather than per-file rules.

## Risks

- The hook is global for the process default. Programs expecting binary default I/O can observe CR/LF translation unless they explicitly request binary mode.
- Since it only changes `_fmode`, already-opened descriptors or later explicit `O_BINARY` opens are not directly forced into text mode.
- Multiple linked premain objects that alter `_fmode` would depend on startup ordering.

## Test and Build Signals

Validation should confirm that linking this object causes default opens to behave as text mode and that explicit binary opens still override the default. Build signals are successful C compilation and resolution of `_fmode`, `O_TEXT`, `O_BINARY`, and `cygwin_premain0` in the Cygwin startup path.
