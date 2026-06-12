# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-read.c

## Purpose

`read` performs GEMDOS file or console reads and normalizes console newline behavior.

## Important APIs and Data Structures

`read(int, void *, size_t)`, `_READ_WRITE_RETURN_TYPE`, `trap1_3f`, `trap1_40`, `GSH_CONIN`, `GSH_CONOUT`.

## Control Flow

It calls Fread for nonnegative descriptors; short console reads get a synthetic `
` appended and echoed to console output.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
