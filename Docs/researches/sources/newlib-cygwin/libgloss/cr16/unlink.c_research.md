# Research: sources/newlib-cygwin/libgloss/cr16/unlink.c

## Purpose

`unlink.c` implements the CR16 low-level `_unlink()` hook for removing simulator-hosted files.

## Important APIs and Data Structures

- Exports `int _unlink(char *path)`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_UNLINK)`.

## Control Flow

The function receives a path pointer and immediately invokes the host service layer with the unlink service code. The simulator or debugger performs the actual file removal and provides the return status.

## Dependencies

The file depends on `HOST_SERVICE` and `SVC_UNLINK` definitions and on simulator support for host filesystem removal. It assumes the path pointer remains valid for the service call.

## Integration Points

`Makefile.inc` archives this source into `libsim.a`. It backs libc `unlink`/`remove` style operations for CR16 simulator programs.

## Risks

The function has no explicit return, no local `errno` handling, and no path validation. Host filesystem semantics may differ from target expectations.

## Test and Build Signals

Signals include successful removal of a host-backed file, correct failures for nonexistent or protected paths, and expected interaction with `_open` when removing files created during simulator tests.
