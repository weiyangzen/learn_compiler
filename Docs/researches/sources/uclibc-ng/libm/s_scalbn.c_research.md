# Research: sources/uclibc-ng/libm/s_scalbn.c

## Purpose
- Implements `scalbln` and `scalbn`, multiplying by powers of two through exponent-field manipulation.
- The file is part of the fdlibm-derived scalar layer where exact IEEE bit patterns, exception side effects, and hidden aliases are more important than abstraction.

## Important APIs/Data Structures
- Public/hidden symbols observed: `scalbln`, `libm_hidden_def`, `scalbn`.
- Included headers: `"math.h"`, `"math_private.h"`, `<limits.h>`.
- Key fdlibm bit-manipulation macros: `EXTRACT_WORDS`, `GET_HIGH_WORD`, `SET_HIGH_WORD`.
- Important constants/data objects: `huge`, `tiny`, `two54`, `twom54`.
- Defines compatibility aliases with `strong_alias` or `strong_alias_untyped`.

## Control Flow
- Extracts the exponent field, normalizes subnormal inputs by scaling with `two54`, and returns zeros unchanged.
- Adds the requested scale to the exponent and handles overflow, underflow, and subnormal-result thresholds explicitly.
- Writes the adjusted exponent back for normal results or rescales by `twom54` for subnormal results.

## Dependencies
- Depends on `math.h` for public math declarations and constants.
- Depends on `math_private.h` for fdlibm word extraction/insertion macros, kernel declarations, and hidden symbol annotations.
- Uses `<limits.h>` to decide whether `scalbn` can alias `scalbln` directly.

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
