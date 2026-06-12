# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/machine/_fpmath.h

## Purpose
Defines the RISC-V long-double bit layout used by math/formatting support.

## Important APIs/Data Structures
Important data structure is `union IEEEl2bits`, exposing `long double` as mantissa low/high fields, exponent, sign, and combined expsign view. Macros define `LDBL_NBIT`, `LDBL_IMPLICIT_NBIT`, mantissa sizes, `mask_nbit_l`, and `LDBL_TO_ARRAY32`.

## Control Flow
No runtime flow; consumers use the union and macros to inspect or serialize `long double` values.

## Dependencies
Includes `stdint.h`; the comments note fixed-width fields are used because ILP32 has a different `unsigned long` size.

## Integration Points
Integrated by machine-independent math code that needs architecture-specific long-double decomposition.

## Risks
Risks are bitfield packing, endianness, and ABI assumptions about RISC-V long-double representation.

## Test/Build Signals
Build signal is successful math library compilation for RISC-V ABIs. Tests should inspect known long-double encodings and array conversion output.
