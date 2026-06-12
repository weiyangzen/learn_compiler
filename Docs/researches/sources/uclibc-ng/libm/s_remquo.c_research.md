# Research: sources/uclibc-ng/libm/s_remquo.c

## Purpose
- Implements `remquo`, returning the IEEE remainder and storing low quotient bits through the caller-supplied pointer.
- The file is part of the fdlibm-derived scalar layer where exact IEEE bit patterns, exception side effects, and hidden aliases are more important than abstraction.

## Important APIs/Data Structures
- Public/hidden symbols observed: `remquo`.
- Included headers: `"math.h"`, `"math_private.h"`.
- Key fdlibm bit-manipulation macros: `GET_HIGH_WORD`.

## Control Flow
- Reads the signs of both operands, computes the sign of the quotient, and estimates `fabs(x / y)`.
- Stores the low seven bits of `lrint(x / y)` with the correct sign into `*quo`.
- Returns the actual IEEE remainder by delegating to `remainder(x, y)`.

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
