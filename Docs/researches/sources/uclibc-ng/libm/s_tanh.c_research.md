# Research: sources/uclibc-ng/libm/s_tanh.c

## Purpose
- Implements public `tanh` with explicit small, medium, large, infinity, and NaN ranges.
- The file is part of the fdlibm-derived scalar layer where exact IEEE bit patterns, exception side effects, and hidden aliases are more important than abstraction.

## Important APIs/Data Structures
- Public/hidden symbols observed: `tanh`.
- Included headers: `"math.h"`, `"math_private.h"`.
- Key fdlibm bit-manipulation macros: `GET_HIGH_WORD`.
- Important constants/data objects: `one`, `tiny`, `two`.

## Control Flow
- Classifies by high word to split tiny, small, medium, large, and non-finite inputs.
- Uses `expm1` formulas for accurate small and moderate magnitudes, saturates large finite values toward signed one, and preserves NaN behavior.
- Applies the original sign at the end so the magnitude code can operate on absolute values.

## Dependencies
- Depends on `math.h` for public math declarations and constants.
- Depends on `math_private.h` for fdlibm word extraction/insertion macros, kernel declarations, and hidden symbol annotations.

## Integration Points
- Used by libm callers as the public scalar implementation and by other libm files through hidden definitions.
- Its exact exception and signed-zero behavior is relied on by wrapper functions, conformance tests, and architecture-specific builds.

## Risks
- Bit-level manipulations are sensitive to IEEE-754 layout assumptions and target endianness macros in `math_private.h`.
- Compiler optimizations can alter intended exception or rounding behavior if volatile temporaries and arithmetic flag-raising idioms are changed.
- Boundary cases around subnormals, maximum finite values, infinities, NaNs, and signed zero require targeted tests.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Hidden symbol annotations are part of the shared-library ABI hygiene; link tests should confirm the public symbol still resolves while internal calls can bind locally.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
