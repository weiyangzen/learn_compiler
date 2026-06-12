# Research: sources/valgrind/none/tests/mips64/test_math.cpp

## Purpose

`test_math.cpp` is a libm/fenv regression test used in the MIPS64 none-test area. It checks rounding-mode-sensitive integer conversion functions, `rint` exception behavior, `nearbyint` non-exception behavior, selected math functions, and floating-point divide-by-zero exception reporting.

## Important APIs/Data Structures

- `DivideByZero()` uses volatile floats to force a runtime `123.0f / 0.0f` operation and suppress unused-result removal.
- `volatile double cube = 27.0` prevents compile-time folding of the `cbrt` test input.
- Fenv APIs: `fesetround`, `feclearexcept`, and `fetestexcept`.
- Math APIs: `lrint*`, `llrint*`, `rint*`, `nearbyint*`, `log`, `tgamma`, and `cbrt`.
- `EPS` is a local tolerance macro for `tgamma(5.0)` and `cbrt(27.0)` pass/fail checks.

## Control Flow

`main()` sets `FE_UPWARD` and `FE_TOWARDZERO` around `lrint`/`llrint` families, printing the rounded integer results. It then tests `rint`, `rintf`, and `rintl` after clearing exceptions, printing whether `FE_INEXACT` becomes set for exact and inexact inputs.

The next section tests `nearbyint` variants after exception clearing, then repeats them under `FE_TOWARDZERO`. The file then prints `log(M_E)`, checks `tgamma(5.0)` and `cbrt(27.0)` within tolerance, clears exceptions, forces divide by zero, and prints the raised `FE_DIVBYZERO | FE_OVERFLOW` mask.

## Dependencies

- Standard headers: `<fenv.h>`, `<limits.h>`, `<math.h>`, `<stdint.h>`, and `<stdio.h>`.
- Requires C++ compilation and linkage with the math library/fenv support on platforms where that is separate.
- Depends on the active floating-point environment being honored by the compiler and runtime.
- Uses `M_E`, which requires the platform math header to expose that constant.

## Integration Points

- Integrates with MIPS64 expected stdout, including an alternate expected file for older GCC behavior.
- Exercises Valgrind's handling of host/libm calls, floating-point rounding mode propagation, and exception flag tracking.
- The divide-by-zero helper checks that Valgrind does not hide hardware or emulated floating-point status changes.

## Risks

- Libm formatting and long-double behavior can vary by compiler, ABI, and C library; the existing older-GCC expected output reflects this risk.
- The `printf("llrintf(1234.01f): ...", llrintl(...))` label is inconsistent with the function called; it is likely intentional expected-output text.
- Optimizer assumptions around floating-point environment can invalidate fenv tests unless the build flags preserve dynamic rounding behavior.
- `M_E` availability is not guaranteed by strict C++ modes on every libc.

## Test/Build Signals

- Runtime stdout should show rounding mode changes, integer rounding results, `FE_INEXACT` mask observations, `tgamma(5.0): PASS`, `cbrt(27.0): PASS`, and a nonzero divide-by-zero exception mask.
- Correctness is established by stdout diffing against the selected `test_math.stdout.exp*`.
- Build signal is successful C++ compilation with fenv and math-library symbols resolved.
