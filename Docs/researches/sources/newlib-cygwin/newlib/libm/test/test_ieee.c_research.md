# Research: sources/newlib-cygwin/newlib/libm/test/test_ieee.c

## Purpose

`test_ieee.c` tests Newlib IEEE floating-point environment helpers. It verifies get/set behavior for rounding mode, exception mask, sticky flags, integer-rounding mode, and checks that changing the rounding mode affects selected arithmetic results.

`test_ieee` is the suite entry point called by `test.c` unless disabled.

## Important APIs and Data Structures

- `#include "test.h"` supplies `newfunc`, `line`, `test_iok`, and `test_mok`.
- `<ieeefp.h>` supplies `fpgetround`, `fpsetround`, `fpgetmask`, `fpsetmask`, `fpgetsticky`, `fpsetsticky`, `fpgetroundtoi`, `fpsetroundtoi`, and constants such as `FP_RN`, `FP_RM`, `FP_RP`, `FP_RZ`, and `FP_X_INV`.
- `dnumber(int msw, int lsw)` constructs a `double` from explicit IEEE high/low words using `__ieee_double_shape_type`.
- Globals `n`, `m`, expected rounded values, and `r1` through `r4` keep arithmetic from being folded into constants.

## Control Flow

`test_ieee` saves the current rounding mode, runs four focused setter/getter tests, runs `test_round`, and restores the original rounding mode.

`test_getround`, `test_getmask`, `test_getsticky`, and `test_getroundtoi` each set a value, call `line`, then verify the getter result with `test_iok`. `test_round` builds near-boundary doubles, switches rounding modes, performs addition and subtraction, and compares exact expected results with `test_mok(..., 64)`.

## Dependencies

- Harness comparison and diagnostic helpers from `test.h` and `test.c`.
- Newlib IEEE floating-point environment API from `<ieeefp.h>`.
- `__ieee_double_shape_type` word layout.
- Target support for changing floating-point rounding mode and observing it in arithmetic.

Only listed files were inspected.

## Integration Points

`test_ieee` is declared in `test.h` and called by `main` in `test.c`. It contributes function labels through `newfunc` and increments the central test count through `line`.

The suite uses `test_mok` from `test.c` for bit-exact double comparison, so its arithmetic expectations depend on the same bit-difference logic as vector tests.

## Risks

- Targets that do not implement all `<ieeefp.h>` controls, or where setters are stubs, will fail these tests.
- Compiler optimization can still threaten rounding-mode tests if arithmetic is folded or reordered; globals are used to reduce that risk.
- `dnumber` assumes a specific high/low word layout.
- The suite restores only the rounding mode, not masks or sticky flags, so it may leave other floating environment state changed.
- Exact arithmetic expectations can vary if extended precision or non-IEEE behavior is active.

## Test and Build Signals

Build success requires the IEEE API and constants to exist. Runtime success is no `test_iok` or `test_mok` diagnostics across mode getter/setter checks and eight arithmetic rounding checks. Failures are labeled with names such as `fpgetround/fpsetround` or `fpsetround`.
