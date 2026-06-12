# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/e_ilogbl.c

## Purpose
Implements the long-double `ilogbl` exponent extraction routine using soft-fp quad-precision decomposition.

## Important APIs/Data Structures
Symbols: `ilogbl`, `switch`.

## Control Flow
The routine unpacks a quad-precision long double, distinguishes zero, normal, infinity, and NaN cases, scans fraction words for subnormal leading bits, and returns the adjusted binary exponent or FP_ILOGB sentinel.

## Dependencies
Includes `soft-fp.h`, `quad.h`, `math.h`.

## Integration Points
Integrated by soft-fp math build rules and libm routines that need software IEEE-754 operations on SPARC64 long/double precision values.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Compile the C object with SPARC target headers and run ABI-level libc tests where available. Soft-fp/libm tests should include normal, zero, subnormal, infinity, and NaN cases.
