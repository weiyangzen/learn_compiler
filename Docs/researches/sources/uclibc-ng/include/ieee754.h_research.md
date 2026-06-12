# Research: sources/uclibc-ng/include/ieee754.h

## Purpose
`ieee754.h exposes union views of IEEE floating-point representations. It lets math code inspect sign`, `exponent`, `mantissa`, `and NaN quiet/signaling fields for float`, `double`, `and extended long double`.

## Important APIs/data structures
The main types are `union ieee754_float`, `union ieee754_double`, `and union ieee854_long_double. Each union contains the native floating value and endian-dependent bitfield structs named ieee and ieee_nan. Bias constants are IEEE754_FLOAT_BIAS`, `IEEE754_DOUBLE_BIAS`, `and IEEE854_LONG_DOUBLE_BIAS`.

## Control flow
There are no functions. Consumers assign to the floating member, then inspect bitfields, or construct bitfields and read the floating member. The preprocessor selects bitfield order based on `__BYTE_ORDER and`, `for multiword values`, `__FLOAT_WORD_ORDER`.

## Dependencies
It includes `<features.h>` and `<endian.h>`. Correctness depends on the target's endian definitions and on compiler bitfield layout matching the expected ABI.

## Integration points
Math library internals and tests use this header to classify NaNs, infinities, subnormals, signs, and exponent ranges without calling higher-level functions. It integrates directly with `endian.h`.

## Risks
Bitfield layout is implementation-defined in C, so this header is tightly coupled to compiler and ABI assumptions. Long-double layout differs widely across architectures, and the `ieee854_long_double` view is not universally valid. Misconfigured floating word order breaks double interpretation on mixed-endian targets.

## Test/build signals
Compile tests should include the header on each supported architecture. Runtime tests should inspect known values such as `1.0`, `-0.0`, infinity, quiet NaN, and signaling-NaN patterns where supported, comparing sign/exponent/mantissa fields against expected endian layout.
