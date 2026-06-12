# Research: sources/newlib-cygwin/newlib/libm/common/sincosf_data.c

## Purpose
`sincosf_data.c` supplies precomputed coefficient and lookup-table data used by newlib libm implementations of sincosf data. It has no public entry point; its purpose is to keep approximation constants in one translation unit with the precision expected by `math_config.h`.

## Important APIs/Data Structures
- The important data are table objects such as `__sincosf_table`, `__inv_pio4`.
- Includes: "fdlibm.h", <stdint.h>, <math.h>, "math_config.h", "sincosf.h".
- Key preprocessor controls/constants: !__OBSOLETE_MATH, TOINT_INTRINSICS, TOINT_INTRINSICS.

## Control Flow
The file initializes constant arrays at load time through static data only. Runtime callers index the tables from companion algorithms, combine table entries with polynomial coefficients, and never call code in this file directly.

## Dependencies
The file depends on "fdlibm.h", <stdint.h>, <math.h>, "math_config.h", "sincosf.h". Companion calls or helpers observed in the source include mostly bit operations, constants, or build variables rather than nested libm calls.
`__OBSOLETE_MATH` gates whether the legacy fdlibm implementation is compiled instead of newer shared implementations elsewhere in the libm tree.

## Integration Points
The table object is consumed by neighboring approximation code through declarations in `math_config.h` or `sincosf.h`. It must be compiled into libm alongside those users so references resolve at link time.

## Risks
- Any coefficient or table-bit change can silently move ULP bounds for the algorithms that consume the data.

## Test/Build Signals
- Build should fail quickly if declarations in `math_config.h` or `sincosf.h` no longer match the table object names or shapes.
- Numerical regression tests for the consuming functions should cover table boundaries and worst-case rounding points.
