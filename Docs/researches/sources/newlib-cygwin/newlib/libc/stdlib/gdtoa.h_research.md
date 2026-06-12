# Research: sources/newlib-cygwin/newlib/libc/stdlib/gdtoa.h

## Purpose

`gdtoa.h` declares the public and hidden interfaces for David Gay's generic dtoa/strtod support as integrated into newlib.

## Important APIs/Data Structures

- `FPI` describes a floating format by precision, minimum/maximum exponent, rounding mode, and sudden-underflow behavior.
- `Bigint` aliases `_Bigint`, and `ULong`/`Long` style types connect to the mprec representation.
- `STRTOG_*` constants classify string-to-floating results, including zero, normal, denormal, NaN, infinity, overflow, underflow, negative, and inexact flags.
- Hidden declarations cover `__strtop*`, `gdtoa`, `freedtoa`, `gethex`, `hexnan`, `strtodg`, and related conversion helpers.

## Control Flow

As a header, this file does not execute control flow. It establishes the compile-time contract used by conversion units: callers fill an `FPI`, pass or receive `_Bigint` storage, and exchange result state through `STRTOG_*` bit fields and function return values.

## Dependencies

`stddef.h` and `reent.h` provide base types and `struct _reent`. The header is consumed with mprec headers and uses `__BEGIN_HIDDEN_DECLS`, `__END_HIDDEN_DECLS`, and `DEF_STRONG` conditionals to manage symbol visibility.

## Integration Points

`gdtoa-gdtoa.c`, `gdtoa-gethex.c`, `gdtoa-hexnan.c`, `gdtoa-ldtoa.c`, and strtod-family code use this header as their shared ABI. It also defines the result vocabulary that callers use to map parser outcomes to errno, floating exceptions, and final binary encodings.

## Risks

- Changing `STRTOG_*` values can silently break cross-file result interpretation.
- `FPI` fields must stay consistent with every target's floating layout.
- Visibility and prototype macros need to work for both ANSI and legacy K&R compilation modes still represented in the gdtoa sources.

## Test/Build Signals

Compile signals are strongest: all gdtoa and strtod-family files should include this header without duplicate declarations or visibility conflicts. ABI checks should confirm `FPI` layout and `STRTOG_*` constants remain stable for external users.
