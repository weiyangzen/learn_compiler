# Research: sources/uclibc-ng/libm/s_nextafter.c

## Purpose
- Implements `nextafter` and the `nexttoward` compatibility entry point by stepping one representable double toward a target value.
- The file is part of the fdlibm-derived scalar layer where exact IEEE bit patterns, exception side effects, and hidden aliases are more important than abstraction.

## Important APIs/Data Structures
- Public/hidden symbols observed: `nextafter`, `libm_hidden_def`, `nexttoward`.
- Included headers: `"math.h"`, `"math_private.h"`, `<float.h>`.
- Key fdlibm bit-manipulation macros: `EXTRACT_WORDS`, `INSERT_WORDS`.
- Defines compatibility aliases with `strong_alias` or `strong_alias_untyped`.

## Control Flow
- Extracts source and destination sign/exponent/fraction words and returns NaN propagation for either NaN input.
- If the source is zero, constructs the minimum subnormal with the destination sign and forces the underflow flag through arithmetic.
- Otherwise increments or decrements the encoded significand by one unit in the direction of the target, then checks overflow and underflow before reinserting words.

## Dependencies
- Depends on `math.h` for public math declarations and constants.
- Depends on `math_private.h` for fdlibm word extraction/insertion macros, kernel declarations, and hidden symbol annotations.
- Uses `<float.h>` to select `nexttoward` aliasing based on long-double and double mantissa width.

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
- Configuration-sensitive branches should be checked under the relevant `__UCLIBC_*`, long-double, and fenv options.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
