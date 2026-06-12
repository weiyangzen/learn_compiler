# Research: sources/newlib-cygwin/newlib/libm/ld80/b_tgammal.c

## Purpose
Implements a true 80-bit extended-precision `tgammal` using BSD gamma approximations, Stirling-style asymptotics, recurrence, and reflection for negative inputs.

## Important APIs/data structures
The exported API is `tgammal`. Internal helpers include `large_gam`, `ratfun_gam`, `small_gam`, `smaller_gam`, and `neg_gam`. `struct Double` carries high/low split values. The file includes `b_logl.c` and `b_expl.c` directly for internal split log and exp helpers.

## Control flow
`tgammal` enters the floating-point wrapper, sends `x >= 6` through `large_gam` and exponentiation, uses recurrence/rational approximations for positive smaller inputs, returns `1/x` near zero, handles non-finite negative inputs, and uses reflection for negative non-integers. Poles at negative integers return NaN through invalid operations.

## Dependencies
Depends on `float.h`, `fpmath.h`, `math.h`, `math_private.h`, `sinpil`, `cospil`, and the included helper files.

## Integration points
Provides the `ld80` public `tgammal` symbol. It also exercises `sinpil`, `cospil`, `lgammal`, and internal log/exp helpers.

## Risks
Reflection near negative integers, recurrence boundaries, and overflow threshold `xmax` are high risk. Direct file inclusion means edits to `b_logl.c` or `b_expl.c` affect this translation unit only.

## Test/build signals
Tests should cover positive recurrence intervals, large overflow boundary, tiny values around zero, negative integer poles, negative non-integers, sign correctness, and comparison with `lgammal`.
