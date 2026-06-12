# Research: sources/newlib-cygwin/winsup/cygwin/math/erfl.c

## Purpose
Implements `erfl and erfcl`, the long-double error function and complementary error function.

## Important APIs/Data Structures
Primary public API(s): `erfl and erfcl`. The file uses scalar floating-point values, standard math helper calls, and in some cases coefficient tables or output pointer parameters specific to the function.

## Control Flow
The implementation selects rational approximations by input range, uses an `expx2l` helper for stable squared exponentials, and mirrors signs for negative arguments. It keeps special cases close to the top-level function so callers receive libm-compatible observable results.

## Dependencies
Includes in this file: `math.h`, `cephes_mconf.h`. It relies on the standard math ABI and compiler floating-point builtins where present.

## Integration Points
Compiles as a standalone C translation unit exporting `erfl and erfcl` for the Cygwin/mingw math runtime.

## Risks
Edge cases around signed zero, NaN, infinity, errno, floating exceptions, and long-double representation can be externally visible to libm users.

## Test/Build Signals
Build signal is successful compilation and symbol export. Runtime tests should compare with a trusted libm/reference implementation across ordinary values, boundaries, NaNs, infinities, zeros, and overflow/underflow thresholds where relevant.
