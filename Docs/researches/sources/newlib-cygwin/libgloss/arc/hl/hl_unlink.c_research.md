# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_unlink.c

## Purpose

`hl_unlink.c` implements hostlink-backed file removal.

## Important APIs and Data Structures

Important APIs are `_hl_unlink(const char *)` and `_unlink(const char *)`. It sends `HL_SYSCALL_UNLINK` with path argument and integer return.

## Control Flow

`_hl_unlink` sends the path to the host, returns the host result, and maps message failure to `errno = ENOSYS` and `-1`. `_unlink` delegates directly.

## Dependencies

It depends on errno, stdint, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file provides the libc unlink hook for hostlink programs.

## Risks

Host-side permissions and path interpretation drive behavior. The local implementation does not translate detailed host errors except through returned status.

## Test and Build Signals

Build signals are resolved `_unlink`. Runtime signals include host files being removed or sensible failures for nonexistent/protected paths.
