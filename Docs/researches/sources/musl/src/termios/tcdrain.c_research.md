# Research: sources/musl/src/termios/tcdrain.c

## Purpose

Implements the termios `tcdrain` entry point around termios structure fields or terminal ioctl operations.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `tcdrain()`.

Kernel-facing API names referenced in the implementation include: `SYS_ioctl`.

## Control Flow

The wrapper either edits fields of a caller-supplied termios structure in place or dispatches an ioctl to the terminal file descriptor. Setter paths validate speed/action values before updating c_cflag or issuing the kernel request.

## Dependencies

Included headers: `<termios.h>`, `<sys/ioctl.h>`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`, `ioctl`.

Kernel ABI dependencies include: `SYS_ioctl`.

## Integration Points

Symbols such as `tcdrain` integrate this file with terminal-control APIs, termios structure consumers, and ioctl-based driver interfaces.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/termios/tcdrain.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: termios tests or pty smoke tests verify speed fields, raw-mode bit changes, ioctl request selection, window size transfer, and invalid argument handling.
