# Research: sources/newlib-cygwin/newlib/libc/machine/x86_64/machine/_fpmath.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/x86_64/machine/_fpmath.h` describes the x86_64 long-double bit layout used by newlib math internals.

## Important APIs and Data Structures

- Important macros: `LDBL_MANH_SIZE`, `LDBL_MANL_SIZE`, `LDBL_NBIT`, `LDBL_TO_ARRAY32`, `mask_nbit_l`.
- `union IEEEl2bits` exposes x86_64 extended-precision long-double fields for mantissa, exponent, sign, and padding.

## Control Flow

Math code includes this header, overlays a `long double` with named bitfields, and uses helper macros to mask the explicit integer bit or export mantissa words into 32-bit arrays.

## Dependencies

The file depends on SysV x86_64 register ABI and `x86_64mach.h` assembler macro definitions.

## Integration Points

This file is part of the x86_64 machine libc layer and supports assembly implementations or math internals selected by the machine build.

## Risks

Assembly routines must preserve the SysV ABI register contract and keep symbol-prefix macros compatible with the configured toolchain.

## Test and Build Signals

Source size signal: 57 lines. header consumers should compile under C and C++ where guarded and validate ABI constants against target headers; x86_64 builds should assemble with the configured symbol prefix and pass memcpy/memset/setjmp or long-double layout consumers.
