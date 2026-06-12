# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-write.c

## Purpose

`write` emits bytes through GEMDOS and normalizes console line endings for C/POSIX output expectations.

## Important APIs and Data Structures

`write`, `writeUntilDoneOrError`, `trap1_40`, `GSH_CONOUT`, and the `lineEnding` string.

## Control Flow

For stdout/stderr console writes it splits on `
`, writes preceding spans, inserts `
`, and reports the original byte count. Other descriptors use one Fwrite trap.

## Dependencies

Depends on Atari TOS/GEMDOS or XBIOS trap wrappers, newlib/POSIX type headers, and `atari-gem_errno` for negative GEMDOS status conversion. It assumes the handle/path conventions declared in `atari-traps.h`.

## Integration Points

Built into `libatari-tos.a` by `Makefile.in` and used by newlib syscall resolution for m68k-atari targets. It cooperates with `atari-crti.S` startup state and the shared trap/errno helpers.

## Risks

The implementation exposes Atari TOS limitations: small integer handles, limited metadata, synchronous trap calls, and partial POSIX semantics. Invalid pointers are generally not defensively checked beyond narrow cases.

## Test and Build Signals

Build signals are successful compilation in the Atari object list and archive inclusion in `libatari-tos.a`. Runtime signals are correct return values, errno mapping on negative GEMDOS results, and behavior matching newlib syscall tests for the supported subset.
