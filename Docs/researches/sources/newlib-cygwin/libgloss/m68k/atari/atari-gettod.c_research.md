# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-gettod.c

## Purpose

Implements `gettimeofday` and `settimeofday` by converting between POSIX seconds and Atari packed date/time fields.

## Important APIs and Data Structures

`gettimeofday`, `settimeofday`, `trap1_2a`, `trap1_2b`, `trap1_2c`, `trap1_2d`, constants for 1970-to-1980 offset and 32-bit time limits.

## Control Flow

Reads Atari date/time, decodes fields, counts days/leaps, and fills `timeval`; setting validates the POSIX range, decomposes seconds to Atari fields, then calls Tsetdate/Tsettime traps.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
