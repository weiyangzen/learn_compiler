# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/endian.h

## Purpose

Selects Xtensa byte order for public `<endian.h>` based on compiler target macros.

## Important APIs/Data Structures

Defines `__BYTE_ORDER` as `__BIG_ENDIAN` when `__XTENSA_EB__` is set, otherwise `__LITTLE_ENDIAN`.

## Control Flow

There is no runtime flow; the preprocessor decides endian constants at compile time.

## Dependencies

Depends on inclusion through `<endian.h>` and compiler-provided Xtensa endian macros.

## Integration Points

Integrated with all libc and application headers requiring endian-aware layout or byte conversion.

## Risks

Wrong compiler target macros would make structure layouts and byte conversions incompatible with the kernel/user ABI.

## Test/Build Signals

Signals are preprocessing tests for big- and little-endian Xtensa targets and successful builds of endian-sensitive headers.
