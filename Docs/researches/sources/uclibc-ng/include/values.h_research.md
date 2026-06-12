# Research: sources/uclibc-ng/include/values.h

## Purpose
Provides obsolete compatibility names for limits and floating-point constants historically exposed by `<values.h>`.

## Important APIs/Data Structures
Defines bit-size macros such as `CHARBITS`, `SHORTBITS`, `INTBITS`, `LONGBITS`, `PTRBITS`, `DOUBLEBITS`, `and FLOATBITS`, `integer min/max aliases such as MININT and MAXLONG`, `high-bit aliases HIBITS and HIBITL`, `and float aliases including MAXDOUBLE`, `MINDOUBLE`, `DMINEXP`, and related macros when float support is enabled.

## Control Flow
The guarded header includes `<limits.h>`, computes integer bit widths from `sizeof(type) * CHAR_BIT`, and conditionally includes `<float.h>` when `__UCLIBC_HAS_FLOATS__` is configured.

## Dependencies
Depends on `features.h`, `limits.h`, `and conditionally float.h. SUS legacy exposure of MAXFLOAT is gated by __UCLIBC_SUSV4_LEGACY__`.

## Integration Points
Supports old source code that has not migrated to `<limits.h>` or `<float.h>`.

## Risks
The header is intentionally obsolete; new code should not grow dependency on it. `PTRBITS` uses `char *` as a proxy for pointer width, so it assumes normal pointer-size representation.

## Test/Build Signals
Compile tests should verify macro availability under float-enabled and float-disabled configurations, and under `__USE_MISC` for `BITSPERBYTE`.
