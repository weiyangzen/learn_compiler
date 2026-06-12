# Research: sources/newlib-cygwin/winsup/cygwin/math/rint.c

## Purpose
Implements `rint and __rint_internal`, the round double to integral value using current mode.

## Important APIs/Data Structures
Primary public API(s): `rint and __rint_internal`. The file uses scalar floating-point values, standard math helper calls, and in some cases coefficient tables or output pointer parameters specific to the function.

## Control Flow
The implementation uses compiler/runtime rounding primitives while preserving floating exception behavior expected by rint. It keeps special cases close to the top-level function so callers receive libm-compatible observable results.

## Dependencies
Includes in this file: `math.h`. It relies on the standard math ABI and compiler floating-point builtins where present.

## Integration Points
Compiles as a standalone C translation unit exporting `rint and __rint_internal` for the Cygwin/mingw math runtime.

## Risks
Edge cases around signed zero, NaN, infinity, errno, floating exceptions, and long-double representation can be externally visible to libm users.

## Test/Build Signals
Build signal is successful compilation and symbol export. Runtime tests should compare with a trusted libm/reference implementation across ordinary values, boundaries, NaNs, infinities, zeros, and overflow/underflow thresholds where relevant.
