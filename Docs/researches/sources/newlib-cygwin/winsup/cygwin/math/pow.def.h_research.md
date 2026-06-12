# Research: sources/newlib-cygwin/winsup/cygwin/math/pow.def.h

## Purpose
Defines the generic `pow` implementation for real power template, using macros so one body can instantiate multiple floating-point widths.

## Important APIs/Data Structures
Primary API is the macro-suffixed `__FLT_ABI(pow)` function for `__FLT_TYPE`. Key data are type macros, floating constants, errno/range constants, and helper calls selected through `__FLT_ABI(...)`.

## Control Flow
The template handles special cases for signed zero, infinities, NaNs, integer exponents, and rounding mode before falling back to log/exp style computation. Exceptional values are separated from ordinary polynomial or kernel computation before returning the final floating result.

## Dependencies
This template depends on `complex_internal.h` for type/constant suffix macros and on standard math/errno/fenv headers included in the template or instantiating source.

## Integration Points
Included by wrapper translation units such as the long-double `powl` source to generate concrete libm exports.

## Risks
Range checks, errno writes, floating exceptions, current rounding mode, signed zero, and integer-exponent detection are part of the ABI-visible math contract.

## Test/Build Signals
Build by compiling an instantiating wrapper with `_NEW_COMPLEX_LDOUBLE` or another selector. Runtime tests should compare against reference libm values around zeros, negative inputs, huge inputs, subnormals, NaNs, infinities, and threshold constants.
