# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/machine/_fpmath.h

## Purpose
defines AArch64 long-double bit-layout helpers used by floating-point math code.

## Important APIs/Data Structures
Macros observed: `LDBL_IMPLICIT_NBIT`, `LDBL_MANH_SIZE`, `LDBL_MANL_SIZE`, `LDBL_NBIT`, `LDBL_TO_ARRAY32`, `mask_nbit_l`. The file defines mantissa word sizes, the implicit/integer bit mask, and array conversion helpers over `stdint.h` integer types.

## Control Flow
There is no runtime flow; compile-time macros describe how long-double storage is decomposed for math routines.

## Dependencies
Observed includes: `<stdint.h>`. The definitions assume the target long-double representation expected by AArch64 newlib math code.

## Integration Points
This file is included by machine-sensitive floating-point math implementation paths that need to inspect or pack `long double` words.

## Risks
Incorrect layout constants can corrupt long-double classification, conversion, or arithmetic helpers across the target.

## Test/Build Signals
Signals are math library builds and long-double conformance tests covering classification, conversion, and boundary mantissa/exponent values.
