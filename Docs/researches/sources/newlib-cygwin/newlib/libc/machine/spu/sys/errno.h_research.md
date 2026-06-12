# Research: sources/newlib-cygwin/newlib/libc/machine/spu/sys/errno.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/sys/errno.h` defines the SPU/Linux errno namespace and reentrant errno access macros.

## Important APIs and Data Structures

- Important macros: `E2BIG`, `EACCES`, `EADDRINUSE`, `EADDRNOTAVAIL`, `EADV`, `EAFNOSUPPORT`, `EAGAIN`, `EALREADY`, `EBADE`, `EBADF`, `EBADFD`, `EBADMSG`.
- Direct includes: `sys/reent.h`.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on direct includes `sys/reent.h`.

## Integration Points

This file contributes SPU machine-specific headers or utility code consumed by the rest of the SPU libc port.

## Risks

Numeric constants and structure layouts must remain ABI-compatible with SPU/Linux expectations.

## Test and Build Signals

Source size signal: 178 lines. header consumers should compile under C and C++ where guarded and validate ABI constants against target headers.
