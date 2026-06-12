# Research: sources/uclibc-ng/include/byteswap.h

## Purpose
This header exposes byte-swap macros for 16-, 32-, and 64-bit integer values.

## Important APIs/Data Structures
It includes `<bits/byteswap.h> and maps bswap_16`, `bswap_32`, `and`, `for GCC`, `bswap_64 to __bswap_*` implementations.

## Control Flow
There is no runtime flow beyond macro expansion.

## Dependencies
It depends on machine-specific optimized definitions in `<bits/byteswap.h>` and GCC for the 64-bit macro exposure.

## Integration Points
Endian conversion code includes this header for efficient compile-time or builtin byte swapping.

## Risks
These are macros and may evaluate arguments according to the underlying `__bswap_*` definitions. Availability of `bswap_64` is compiler-gated.

## Test/Build Signals
Compile-time checks can verify `bswap_16(0x1234) == 0x3412` and equivalent 32/64-bit transformations.
