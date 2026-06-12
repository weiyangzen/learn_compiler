# Research: sources/newlib-cygwin/newlib/libm/common/cosf.c

## Purpose
`cosf.c` provides the non-obsolete single-precision cosine implementation. It is a fast table-assisted implementation with separate paths for tiny, moderate, large, and invalid inputs.

## Important APIs/Data Structures
The public API is `float cosf(float y)`. It uses `sincos_t`, `__sincosf_table`, `abstop12`, `pio4`, `reduce_fast`, `reduce_large`, `sinf_poly`, `asuint`, and `__math_invalidf`.

## Control Flow
For `|y| < pi/4`, the function returns `1.0f` for tiny values and otherwise evaluates a cosine polynomial through `sinf_poly`. For moderate values below `120.0f`, it uses `reduce_fast` to reduce the range and selects sine or cosine table entries/signs by quadrant. For finite large inputs, it uses `reduce_large` on the raw bits and again selects signs by quadrant. Infinite or NaN inputs are routed to `__math_invalidf`.

## Dependencies
The file depends on `fdlibm.h`, `<stdint.h>`, `<math.h>`, `math_config.h`, and `sincosf.h`. It is compiled only when `!__OBSOLETE_MATH`.

## Integration Points
`cosf` is listed in `%C%_fsrc` in `common/Makefile.inc`. It shares range-reduction tables and polynomial helpers with `sinf`/`sincosf`, and it uses the common single-precision error helper from `math_errf.c`.

## Risks
Accuracy depends on the consistency of `sincosf.h` tables and range-reduction helpers. The code assumes IEEE-style float bit layout through helper functions. Large-input reduction is especially sensitive to quadrant/sign handling.

## Test/Build Signals
Tests should cover tiny values, values around `pi/4`, quadrant boundaries, large finite arguments, infinities, NaNs, and ULP comparison against a high-precision reference. Build signals include `!__OBSOLETE_MATH` configurations compiling this object and linking with `sincosf_data`.
