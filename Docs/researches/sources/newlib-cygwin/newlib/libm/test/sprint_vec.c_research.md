# Research: sources/newlib-cygwin/newlib/libm/test/sprint_vec.c

## Purpose

`sprint_vec.c` is a generated-style data vector for Newlib libm/stdio formatting tests. It defines `sprint_doubles[]`, a large table of double values, expected formatted strings, and `printf`-style format specifiers. The harness can use this table to verify that floating-point conversion produces the exact expected textual output across exponent, fixed, and general formats.

## Important APIs and Data Structures

- `#include "test.h"` supplies the `sprint_double_type` definition and the harness-side declarations that know how to consume this table.
- `sprint_double_type sprint_doubles[]` is the only object defined by this file.
- Each substantive entry is a flat record with `__LINE__`, a `double` literal, an expected output string, and a format string such as `%f`, `%e`, `%E`, `%g`, `%G`, and variants with flags, widths, precisions, signs, zero padding, and alternate form.
- The final `0` entry is the table terminator used by the harness to stop iteration.

## Control Flow

This file has no functions and no direct runtime branching. Control flow is data-driven: a separate test runner includes or links this vector, walks `sprint_doubles[]` until the terminating `0`, formats each double with the supplied format string, and compares the resulting string against the expected string. `__LINE__` gives the harness a stable source location for diagnostics when one vector entry fails.

The table exercises negative and positive values over a wide exponent range, including very small magnitudes that round to signed or unsigned zero in fixed formats and very large magnitudes that require exponential or long fixed decimal rendering. It also includes a conditional `#endif` near the end, indicating that part of the generated table may be controlled by preprocessor state established outside the visible excerpt or by earlier conditional lines in the same file.

## Dependencies

The direct dependency is `test.h`; all type layout, table interpretation, and comparison logic are external to this source file. The behavior being tested depends on the C library floating-point formatting implementation, locale-insensitive decimal output assumptions, the compiler's representation of double literals, and preprocessor handling of `__LINE__` and any conditional regions.

## Integration Points

`sprint_doubles[]` integrates with the Newlib libm/stdio test harness as an externally visible test vector. It is likely grouped with other generated `*_vec.c` files under `newlib/libm/test`, where each file contributes data for one operation or output family. The harness contract is positional: changing the order or meaning of fields would require a matching change in `sprint_double_type` consumers.

## Risks

- Exact string expectations make this table sensitive to rounding rules, dtoa algorithms, compiler floating-literal parsing, and target floating-point ABI details.
- Width, precision, alternate-form, sign, and zero-padding cases have many corner cases; small formatting implementation changes can create broad diffs.
- The sentinel is a bare `0` in a flat initializer. Removing or misplacing it can cause the harness to read beyond the vector.
- `__LINE__` is useful for diagnostics but can make regenerated vectors noisy if entries are added or removed.
- Any unresolved or mismatched preprocessor conditional around the late `#endif` would break standalone compilation.

## Test and Build Signals

Useful build signals are successful compilation of this vector with the rest of the Newlib test harness and a valid definition of `sprint_double_type` from `test.h`. Runtime signals are all `sprint_doubles[]` cases passing exact string comparison, especially fixed-format rounding to zero, exponent formatting, alternate-form decimal point retention, signed output, padding, and wide exponent cases. Failures should report the stored `__LINE__` value, the input double, the format string, the expected string, and the actual formatted output.
