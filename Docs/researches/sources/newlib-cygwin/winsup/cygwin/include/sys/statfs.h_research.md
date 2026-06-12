# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/statfs.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/statfs.h` is a compatibility wrapper that exposes legacy `statfs` include compatibility through the standard `statfs.h` path.

## Important APIs/Data Structures

`struct statfs`, `statfs`, and `fstatfs` via `sys/vfs.h`

## Control Flow

There is no runtime control flow in this header. Inclusion is guarded, then the file delegates to the Cygwin-specific provider header so portable code can include the conventional POSIX/Linux path.

## Dependencies

Direct dependencies are `sys/vfs.h`.

## Integration Points

It integrates source code that expects `statfs.h` with the Cygwin implementation header and the libc build/install include layout.

## Risks

The main risk is ABI or macro drift between the wrapper path and the provider header. Because this file intentionally adds little logic, accidental extra declarations here could create duplicate or inconsistent public interfaces.

## Test/Build Signals

Build signals are successful preprocessing and compilation of consumers including `statfs.h` and the delegated provider header.
