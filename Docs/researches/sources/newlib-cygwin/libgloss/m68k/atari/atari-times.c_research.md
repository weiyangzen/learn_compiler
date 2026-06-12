# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-times.c

## Purpose

`times` reports process and elapsed clock ticks using the Atari 200 Hz system counter.

## Important APIs and Data Structures

`times(struct tms *)`, `read200hzMem`, `trap14_26`, `_atari_4ba_at_prg_start`, and `CLK_TCK`.

## Control Flow

It reads privileged address `0x4ba` via XBIOS supervisor callback, converts 200 Hz ticks to libc clock ticks, subtracts the startup tick, and fills only user time meaningfully.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
