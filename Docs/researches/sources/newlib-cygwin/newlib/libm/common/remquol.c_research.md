# Research: sources/newlib-cygwin/newlib/libm/common/remquol.c

## Purpose
`remquol.c` provides the `remquol` long-double API on targets where `_LDBL_EQ_DBL` makes `long double` ABI-compatible with `double`. The implementation forwards to `remquo` instead of carrying a separate extended-precision algorithm.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `remquol`.
- Includes: <math.h>, "local.h".
- Key preprocessor controls/constants: _LDBL_EQ_DBL.

## Control Flow
Compilation enters the only function body when `_LDBL_EQ_DBL` is defined. `remquol` converts through the compatible type system and immediately returns `remquo(...)`; when the macro is absent this file contributes no independent implementation.

## Dependencies
The file depends on <math.h>, "local.h". Companion calls or helpers observed in the source include remquo.

## Integration Points
The exported symbol is part of newlib `libm` and is selected by the build for the target precision model. Public callers reach it through `<math.h>`, while internal code relies on fdlibm helper macros for exact IEEE behavior.

## Risks
- Quotient masking depends on `INT_MAX`, so small-int targets need coverage distinct from 32-bit and wider targets.
- The file intentionally does not provide real extended precision when `_LDBL_EQ_DBL` is false; another implementation must satisfy the symbol on those targets.

## Test/Build Signals
- Build once with `_LDBL_EQ_DBL` enabled to confirm the forwarding symbol is emitted, and on extended-precision targets to confirm another object supplies the long-double symbol.
- Runtime checks should compare the wrapper with the corresponding double function for normal values, signed zeros, infinities, and NaNs.
