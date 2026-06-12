# Research: sources/newlib-cygwin/newlib/libm/complex/cproj.c

## Purpose
This source implements Newlib's complex projection onto the Riemann sphere for the C99 complex math library. It is part of the precision-specific complex API surface provided by `libm`.

## Important APIs/Data Structures
The public entry point defined here is `cproj` for double inputs. Local constants/macros are none visible. It includes `<complex.h>`, `<sys/cdefs.h>`, `<complex.h>`, `<math.h>`, `"../common/fdlibm.h"` and calls `isinf`, `creal`, `cimag`, `REAL_PART`, `IMAG_PART`, `copysign`.

## Control Flow
The function checks for infinite real or imaginary components and maps infinities to the Riemann-sphere projection; finite values pass through unchanged.

## Dependencies
Key dependencies are C99 `<complex.h>` types and accessors, elementary `<math.h>` functions. The implementation also relies on compiler support for C99 `_Complex` arithmetic and Newlib's libm build linking the required scalar math functions.

## Integration Points
The symbol is exported from Newlib `libm` as part of the `<complex.h>` API. It integrates with sibling precision variants, private Cephes helpers where needed, and callers that expect ISO C99 complex semantics.

## Risks
Risks include branch-cut compatibility, signed-zero preservation, overflow/underflow in intermediate scalar operations, and precision-specific drift between float, double, and long-double variants. Delegating implementations inherit edge-case behavior from the functions they call.

## Test/Build Signals
Build signals are successful compilation and inclusion in the complex libm source list. Test signals should cover ordinary values plus zeros, signed zeros, infinities, NaNs, very large magnitudes, and branch-cut boundary cases compared with C99 expected behavior or another conforming libm.
