# Research: sources/newlib-cygwin/newlib/libm/test/test.c

## Purpose

`test.c` is the main driver and shared assertion implementation for this Newlib test program. It parses command-line options, calls enabled test suites, tracks tested line count and inaccuracy count, and implements comparison helpers used by the listed suite files.

It also contains floating-point bit-difference logic used to evaluate numeric results at the IEEE word level.

## Important APIs and Data Structures

- `main(int ac, char **av)` orchestrates the suite.
- Global `int verbose` controls line-number progress output.
- Static `count` records calls to `line`, and global `inacc` records detected inaccuracies.
- `newfunc(const char *)` updates the active diagnostic function name.
- `line(int)` records the current source/test line and increments `count`.
- `bigger(__ieee_double_shape_type *, __ieee_double_shape_type *)` compares encoded double words.
- `mag_of_error(double, double)` returns the first differing bit position, or `64` for exact equality.
- `test_sok`, `test_scok`, `test_iok`, `test_eok`, and `test_mok` implement string, prefix string, integer, errno, and floating checks.
- Globals `redo`, `reduce`, and `strtod_vector` are harness state flags.

## Control Flow

`main` initializes all test groups enabled, calls `bt()`, parses flags, then invokes `test_cvt`, `test_math2`, `test_string`, `test_math`, `test_is`, and `test_ieee` depending on disable options. It prints a final summary with tested count and `inacc`.

The comparison helpers use `newfunc` and `line` state. `test_mok` computes `mag_of_error`, allows a special zero case, and reports mismatches when the first differing bit is below the permitted threshold.

`bt()` computes `0.0 / 0.0` and prints the result, apparently to force or observe NaN behavior before the suite runs.

## Dependencies

- `test.h` for declarations, suite prototypes, and shared structs.
- `<math.h>`, `<ieeefp.h>`, and Newlib's `__ieee_double_shape_type`.
- `<string.h>` for option parsing and string comparisons.
- The suite entry points declared in `test.h`.

Only listed source files were researched for integration details.

## Integration Points

This file is the executable entry point. The listed `string.c`, `test_is.c`, and `test_ieee.c` files are called directly from `main`; vector wrappers integrate indirectly through `test_math` or `test_math2`, which are declared but not in this work item.

All listed tests rely on `newfunc`, `line`, and the `test_*ok` helpers for diagnostics and global error accounting.

## Risks

- Several functions use old-style K&R declarations or implicit return types, including `line` and `bt`.
- Option names include truncated spellings such as `-nostrin` and `-noiee`, which may surprise callers.
- `bt()` deliberately divides by zero before tests run, which can be problematic on targets with trapping floating-point exceptions.
- `test_string` increments its own `errors` counter on some failures, so the final `inacc` summary can undercount string failures.
- Word-level double comparison assumes the Newlib IEEE shape type and compatible word ordering.

## Test and Build Signals

Build success requires all enabled suite entry points and Newlib IEEE floating declarations to link. Runtime success is the final summary showing zero `inacc` and no helper diagnostics. `-v` can be used to show each recorded line through `line`.
