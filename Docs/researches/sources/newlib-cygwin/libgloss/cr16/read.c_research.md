# Research: sources/newlib-cygwin/libgloss/cr16/read.c

## Purpose

`read.c` implements the CR16 low-level `_read()` hook for simulator-backed file or console input.

## Important APIs and Data Structures

- Exports `int _read(int fd, char *buffer, int nbytes)`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_READ)`.

## Control Flow

The function receives a descriptor, destination buffer, and byte count, then transfers to the host service layer. The simulator service is expected to read data into `buffer` and return the byte count or error result.

## Dependencies

The code depends on the CR16 host service ABI for argument passing, buffer writes, and return values. `HOST_SERVICE` and `SVC_READ` must be available through the syscall header setup.

## Integration Points

`Makefile.inc` archives this file into `libsim.a`. Newlib's `read`, stdio input, and host-backed file input paths depend on this low-level symbol in simulator configurations.

## Risks

The function performs no local validation of `buffer` or `nbytes`. There is no explicit `return`, so the macro and ABI must produce the return value. Blocking and EOF behavior are delegated to the simulator.

## Test and Build Signals

Signals include successful reads from stdin and files opened by `_open`, correct EOF and error reporting, and no buffer corruption beyond the requested byte count in simulator tests.
