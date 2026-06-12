# Research: sources/newlib-cygwin/newlib/libm/common/hypotl.c

## Purpose
`hypotl.c` implements the public long-double hypotenuse function `hypotl`.

## Important APIs/Data Structures
The public API is `long double hypotl(long double x, long double y)`. It delegates to `hypot` when `long double` equals `double`, otherwise calls `__ieee754_hypotl` and applies errno handling based on `_LIB_VERSION`.

## Control Flow
For `_LDBL_EQ_DBL`, the function immediately returns `hypot(x, y)`. Otherwise it computes `z = __ieee754_hypotl(x, y)`, returns it directly in IEEE mode, and in POSIX mode sets `errno = ERANGE` and returns `HUGE_VAL` if the finite inputs overflowed to a non-finite result.

## Dependencies
Dependencies are `<math.h>`, `<errno.h>`, and `fdlibm.h`. The non-wrapper path depends on `__ieee754_hypotl`, `finitel`, `_LIB_VERSION`, and `_IEEE_`.

## Integration Points
`hypotl` is part of `%C%_lsrc` when long double is enabled. It wraps the lower-level IEEE implementation with public error semantics.

## Risks
Correct errno behavior depends on `_LIB_VERSION` and `finitel` classification. The fallback to double precision on `_LDBL_EQ_DBL` is intentional but reduces precision only where the ABI already defines long double as double.

## Test/Build Signals
Tests should cover finite overflow, ordinary finite values, infinities, NaNs, and `_IEEE_LIBM` versus POSIX errno behavior. Build signals include successful link of `__ieee754_hypotl` on non-`_LDBL_EQ_DBL` targets.
