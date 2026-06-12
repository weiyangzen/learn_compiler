# Research: sources/newlib-cygwin/winsup/cygwin/math/lgammal.c

## Purpose
Implements `lgammal, lgammal_r, __lgammal_r`, the long-double log gamma.

## Important APIs/Data Structures
Primary public API(s): `lgammal, lgammal_r, __lgammal_r`. The file uses scalar floating-point values, standard math helper calls, and in some cases coefficient tables or output pointer parameters specific to the function.

## Control Flow
The implementation uses reflection for negative inputs, rational approximations for small/medium ranges, and Stirling expansion for large values while reporting the sign through `signgam` or caller storage. It keeps special cases close to the top-level function so callers receive libm-compatible observable results.

## Dependencies
Includes in this file: `cephes_mconf.h`. It relies on the standard math ABI and compiler floating-point builtins where present.

## Integration Points
Compiles as a standalone C translation unit exporting `lgammal, lgammal_r, __lgammal_r` for the Cygwin/mingw math runtime.

## Risks
Edge cases around signed zero, NaN, infinity, errno, floating exceptions, and long-double representation can be externally visible to libm users.

## Test/Build Signals
Build signal is successful compilation and symbol export. Runtime tests should compare with a trusted libm/reference implementation across ordinary values, boundaries, NaNs, infinities, zeros, and overflow/underflow thresholds where relevant.
