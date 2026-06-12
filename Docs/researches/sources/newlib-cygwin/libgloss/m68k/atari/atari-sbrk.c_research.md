# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-sbrk.c

## Purpose

`sbrk` grows the Atari heap between `_HeapPtr` and the current user stack pointer.

## Important APIs and Data Structures

`sbrk(int)`, external `_HeapPtr` and `_heapbase`, inline assembly to read `a7`.

## Control Flow

It computes the proposed heap pointer, compares it against the current stack, updates `_HeapPtr` on success, or returns `(char *)-1` with `ENOMEM`.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
