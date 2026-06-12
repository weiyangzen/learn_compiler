# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtorx.c

## Purpose
Packs generalized gdtoa parse results into 80-bit extended long double representation.

## Important APIs/Data Structures
Defines `ULtox(__UShort *L, __ULong *bits, Long exp, int k)` and `_strtorx_l(...)` under long-double configurations. Uses an `FPI` with 64 mantissa bits and x87-style exponent bounds.

## Control Flow
`_strtorx_l` prepares the `FPI`, calls `_strtodg_l`, then `ULtox` writes zero, denormal, normal, infinity, NaN, NaN payload, and sign fields into the long-double storage.

## Dependencies
Includes `mprec.h` and `gdtoa.h`; depends on `_strtodg_l`, `__builtin_nanl`, and `IEEE_MC68k`/`IEEE_8087` word ordering.

## Integration Points
Called from `strtold.c` when `LDBL_MANT_DIG == 64`. It bridges the generic gdtoa engine to the platform long-double ABI.

## Risks
The explicit integer bit and exponent bias are easy to break across ABIs. Incorrect endian macro selection corrupts every result.

## Test/Build Signals
80-bit long-double targets should test precision beyond double, denormals, infinities, NaNs, sign bits, and rounding modes.
