# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-open.c

## Purpose

`open` translates POSIX open flags into GEMDOS open/create/append behavior.

## Important APIs and Data Structures

`open(const char *, int, int)`, local `O_CREAT`, `O_APPEND`, `O_EXCL`, `O_TRUNC` constants, `trap1_3d`, `trap1_3c`, `trap1_42`, `trap1_3e`.

## Control Flow

It attempts Fopen unless truncating, creates when requested or truncating, enforces exclusive-create failure, seeks to end for append, and returns the GEMDOS handle or -1.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
