# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-lseek.c

## Purpose

`lseek` maps POSIX seek requests onto GEMDOS Fseek.

## Important APIs and Data Structures

`lseek(int, off_t, int)`, `trap1_42`, `SEEK_SET`, `SEEK_CUR`, `SEEK_END`.

## Control Flow

Standard descriptors 0-2 return success without movement; other nonnegative descriptors translate `whence` to GEMDOS mode and call the trap.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
