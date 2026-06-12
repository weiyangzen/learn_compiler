# Research: sources/newlib-cygwin/newlib/libm/test/acoshf_vec.c

## Purpose

`acoshf_vec.c` supplies the single-precision vector table for validating Newlib libm's `acoshf` implementation. It mirrors the `acosh` coverage pattern while encoding expected results in float precision.

The data targets domain rejection below `1`, the boundary behavior at `1`, and increasing valid results for larger positive inputs.

## Important APIs/Data Structures

- Includes `test.h`.
- Defines `one_line_type acoshf_vec[]`, with 284 vector rows followed by the zero sentinel.
- Uses the same row shape as the double table: tolerance/metadata, `__LINE__`, expected result words, and input argument words.
- Defines `test_acoshf(m)`, which calls `run_vector_1(m, acoshf_vec, (char *)(acoshf), "acoshf", "ff")`.
- The `"ff"` signature marks a float-returning function with a float input, even though the encoded words still occupy the shared `one_line_type` layout.

## Control Flow

`test_acoshf(m)` delegates all execution to `run_vector_1`. The runner walks `acoshf_vec` until `0,};`, decodes the row input as a float argument, calls `acoshf`, and compares the actual float result with the expected encoded value under the row's tolerance.

Rows below `1.0` expect the domain-error pattern represented by result `64.0000` and exception metadata. The valid section starts at `f(1.00000)`, where the expected float result is exactly zero, then proceeds through values such as `f(1.01000)` and larger positive samples up to `f(29.5000)`.

## Dependencies

This file depends on:

- `test.h` for the vector data type and runner.
- The libm `acoshf` symbol.
- The common libm test convention for float tables and `"ff"` signatures.
- IEEE-style float result representation inside the shared word-pair fields.

## Integration Points

The file integrates through the `test_acoshf` wrapper, which the libm test driver can invoke alongside the other float-vector tests. It is the float counterpart to `acosh_vec.c`; differences in expected low words reflect float rounding and precision rather than a different test harness.

## Risks

- Domain behavior below `1.0` is central to the table. If `acoshf` changes how it raises exceptions or represents invalid results, many rows can fail even when the mathematical branch is intentional.
- Float precision rows use smaller tolerances than the double table in places and expected low words are padded/rounded; regenerating with a different reference can create broad churn.
- The `x == 1.0` boundary expects zero for `acoshf`, so a signed-zero or tiny-rounding change may be visible to the vector harness.
- The old-style `test_acoshf(m)` declaration and function-pointer cast rely on compatibility with the surrounding Newlib test framework.

## Test/Build Signals

Build success is signaled by compiling this file with `test.h`, `run_vector_1`, and `acoshf` available. Runtime success is `test_acoshf` completing 284 rows, preserving expected domain failures below `1`, and matching float-rounded outputs for valid inputs from `1.0` through the high positive sweep.
