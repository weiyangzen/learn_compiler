# Research: sources/newlib-cygwin/newlib/libm/common/exp.c

## Purpose
`exp.c` implements the non-obsolete double-precision natural exponential function `exp`.

## Important APIs/Data Structures
The public API is `double exp(double x)`. It uses `struct exp_data __exp_data` fields via macros for table entries, polynomial coefficients, `InvLn2N`, split `-ln2/N`, and rounding shifts. Helper functions are `specialcase` and `top12`.

## Control Flow
The function first classifies tiny, large, infinite, and NaN inputs from the top exponent bits. Ordinary inputs are reduced as `x = k*ln2/N + r`, then a table entry approximates `2^(k/N)` and a polynomial approximates `exp(r)-1`. `specialcase` handles overflow and subnormal underflow ranges where the computed scale exponent cannot be directly represented.

## Dependencies
The file depends on `fdlibm.h`, `<math.h>`, `<stdint.h>`, and `math_config.h`. It requires `__exp_data` from `exp_data.c` and error helpers such as `__math_uflow`, `__math_oflow`, `check_uflow`, and `check_oflow`.

## Integration Points
`exp` is included in the common double source list and is also aliased by `fdlibm.h` as `__ieee754_exp` when obsolete math wrappers are disabled. `pow.c` contains a related inline exponential path that shares the same table and polynomial layout.

## Risks
The code is tightly coupled to `EXP_TABLE_BITS`, polynomial order, and table contents. Directed rounding and subnormal paths rely on explicit evaluation barriers and errno policy from `math_config.h`. Bit manipulation assumes IEEE-754 double representation.

## Test/Build Signals
Tests should cover tiny inputs, overflow thresholds, underflow thresholds, infinities, NaNs, rounding modes, and ULP checks across dense samples. Build signals include compiling only under `!__OBSOLETE_MATH` and linking with `exp_data.c` and `math_err.c`.
