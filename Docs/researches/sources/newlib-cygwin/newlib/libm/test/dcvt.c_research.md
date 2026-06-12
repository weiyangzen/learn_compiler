# Research: sources/newlib-cygwin/newlib/libm/test/dcvt.c

## Purpose

`dcvt.c` implements decimal conversion helpers used by the libm/newlib conversion tests. It formats `double` values into `e`, `f`, and `g`-style strings, and exposes `fcvtbuf`, `ecvtbuf`, and `gcvt`-compatible entry points for test use.

## Important APIs/Data Structures

- `powers[]` is a small decimal scaling table used by `normalize` to move values by powers of ten efficiently.
- `cvt_info_type` carries conversion state: destination buffer, normalized value, saved original value, sign, exponent fields, output style, decimal limits, buffer size, decimal-point behavior, and output indexes.
- `nextdigit(double *value)` multiplies the fractional normalized value by ten, extracts one digit with `modf`, and updates the residual fraction.
- `normalize` and `renormalize` convert an input magnitude into a value below one and maintain the decimal exponent.
- `round` performs textual rounding in place when possible, or renormalizes after adding a decimal rounder when all printed digits are nines.
- `_cvte` emits scientific notation digits and exponent suffix.
- `_cvtf` emits fixed-format digits, optional decimal point, leading fractional zeros, and rounded output.
- `_dcvt` selects `e`, `f`, or `g` formatting behavior.
- `fcvtbuf`, `ecvtbuf`, and `gcvt` are public conversion-style entry points.

## Control Flow

All entry points first reject non-finite values through `print_nan`, which returns padded `"nan"` or `"infinity"` text. Finite values go through `normalize`, which records the sign, scales the magnitude with `powers[]`, and then calls `renormalize` to ensure the working value is in the expected fractional range with a consistent decimal exponent.

`_dcvt` then branches by requested conversion type. `f` and `F` set fixed decimal-place limits and call `_cvtf`; `e` and `E` set scientific decimal-place limits and call `_cvte`; `g` and `G` choose scientific notation when the exponent is at least the precision or less than `-4`, otherwise fixed notation, trimming trailing zeros when the caller did not request an always-present decimal point.

Both `_cvte` and `_cvtf` generate digits with `nextdigit`, call `round` using the next unprinted digit, and may recursively re-run formatting when rounding changes the normalized value or exponent. `fcvtbuf` and `ecvtbuf` use `_cvtf` with `dot_never`, then return decimal-point and sign metadata through output pointers.

## Dependencies

The file depends on standard headers for limits, math classification, `modf`, I/O type definitions, floating-point constants, allocation/abort support, and string copying. It includes `<ieeefp.h>`, so it expects an environment that provides `finite` and related IEEE floating-point support. Callers must provide a sufficiently large buffer; this implementation internally assumes `_MAX_CHARS`/512-byte space.

## Integration Points

`dvec.c` supplies data that can validate these conversion routines. Higher-level test drivers can call `fcvtbuf`, `ecvtbuf`, `gcvt`, or `_dcvt` and compare returned text, decimal-point position, and sign against expected vectors. The implementation also shadows familiar C library conversion names, so link order matters if tests intend to use this local implementation rather than a libc-provided one.

## Risks

The conversion algorithm is hand-written and decimal-scaling based, so it is sensitive to binary floating-point rounding, boundary cases around powers of ten, all-nine rounding, very small values, and very large values. Several buffers are treated as fixed 512-byte destinations without dynamic size enforcement from the public API. `round` shares a name with the C math `round` function, which can conflict with modern prototypes. Recursive reformatting after rounding should terminate, but changes near exponent boundaries are the highest-risk cases. Non-finite formatting pads to the requested precision, which may surprise callers expecting standard `printf` spelling rules.

## Test/Build Signals

Build signals include successful compilation with `<ieeefp.h>` and no fatal conflict with the standard `round` declaration on the selected C mode. Runtime signals include `dvec.c` conversions matching expected digit strings, decimal positions, signs, and `g`/`e`/`f` formatting decisions; correct rounding of all-nine cases; correct behavior for zero, negative values, non-finite values, and exponent thresholds at precision and `-4`.
