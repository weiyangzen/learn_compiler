# Research: sources/newlib-cygwin/libgloss/cr16/_rename.c

## Purpose

`_rename.c` implements the CR16 low-level `_rename()` syscall hook for simulator-backed file renaming.

## Important APIs and Data Structures

- Exports `int _rename(char *from, char *to)`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_RENAME)`.

## Control Flow

The function receives source and destination path pointers and immediately enters the host service layer with the rename service code. The simulator or debugger is expected to perform the actual file operation and return the result according to the CR16 calling convention.

## Dependencies

The file depends on the host service ABI preserving the function arguments in the expected registers or stack locations. `HOST_SERVICE` and `SVC_RENAME` must be defined by the target syscall support headers.

## Integration Points

`Makefile.inc` includes this file in `libsim.a`, where it satisfies newlib's low-level rename hook. It integrates target code with host filesystem operations in simulator runs.

## Risks

There is no explicit `return` statement, so correctness depends fully on the service macro returning a value in the ABI result register. Path pointer lifetime and host path interpretation are outside this file. Compilation fails if the CR16 service macro is not available.

## Test and Build Signals

Signals include successful archive inclusion in `libsim.a`, a CR16 program resolving `_rename`, simulator tests renaming a host-backed file, and correct error propagation for missing source paths or invalid destinations.
