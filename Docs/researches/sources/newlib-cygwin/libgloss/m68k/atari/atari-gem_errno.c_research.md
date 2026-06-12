# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-gem_errno.c

## Purpose

Implements conversion from GEMDOS negative error values to POSIX-style `errno` values for Atari libgloss wrappers.

## Important APIs and Data Structures

Exports `gem_error_to_errno(int)`. Uses `<errno.h>` and constants from `atari-gem_errno.h`; maps many GEMDOS codes to `EIO`, `EINVAL`, `ESPIPE`, `EROFS`, `ENODEV`, `ENOENT`, `EMFILE`, `EACCES`, `EBADF`, `ENOMEM`, `EXDEV`, `ENOLCK`, `ENAMETOOLONG`, `ENOEXEC`, and `EMLINK`.

## Control Flow

The function initializes `errno` to `ENOSYS`, switches on the GEMDOS code, assigns a POSIX errno for recognized cases, and for generic/unhandled values sets `errno` to the negated GEMDOS value.

## Dependencies

Depends on standard errno definitions and the error constants declared in the companion header.

## Integration Points

All trap-backed Atari syscall wrappers use this file to present newlib-compatible failures after GEMDOS/XBIOS calls.

## Risks

The mapping is explicitly approximate, not one-to-one. The default `-gem_error` fallback may produce nonstandard errno values, and `GEM_ERROR` maps to 1 by fallback rather than a named errno.

## Test and Build Signals

Signals include deterministic errno values for file-not-found, invalid-handle, access-denied, no-memory, and unsupported cases in Atari syscall tests.
