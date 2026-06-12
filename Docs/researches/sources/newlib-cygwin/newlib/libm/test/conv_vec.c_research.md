# Research: sources/newlib-cygwin/newlib/libm/test/conv_vec.c

## Purpose

This file provides the `doubles[]` dataset used by conversion tests. It is a large table of string-to-double expectations for decimal scanning APIs such as `strtod`, `strtof`, `atof`, and `atoff`.

The dataset covers invalid strings, partial scans, signs, whitespace, decimal points, exponent markers, exponent signs, leading zeros, small fractional values, large exponents, and trailing garbage. Each case records both the expected numeric value and the expected scan end offset.

## Important APIs and Data Structures

- `#include "test.h"` supplies the `double_type` structure definition used by the table.
- `double_type doubles[]` is the only defined symbol in the file.
- Each logical row has four fields: `__LINE__`, input string, expected `double` value, and expected end-scan offset.
- A terminal `0` sentinel ends the array so consumers can loop until `pd->string` becomes false.
- The file contains a large `#ifndef __PCCNECV70__` region, excluding a substantial portion of cases for that preprocessor environment.

## Control Flow

This file has no executable control flow. Its behavior is entirely data-driven:

1. A consumer initializes a pointer to `doubles`.
2. The consumer reads the source line, string, expected value, and expected scan length.
3. The consumer calls a conversion API and compares both numeric result and consumed length.
4. The consumer advances until the sentinel row.

The assigned `convert.c` file is one such consumer through its `extern double_type doubles[]` declaration and `iterate` helper.

## Dependencies

- `test.h` for the `double_type` layout.
- Consumers must agree with the field order and sentinel convention.
- Conversion test drivers must supply the actual calls and assertions; this file only supplies input and expected-output data.

No unlisted source files were inspected for this report.

## Integration Points

- `convert.c` uses `doubles[]` through a global pointer `pd`.
- The `line` helper in the consumer receives the stored `__LINE__` value for failure reporting.
- `strtod` and `strtof` consumers validate both the converted numeric value and `tail - pd->string`.
- `atof` and `atoff` consumers validate only the numeric value because those APIs do not expose the end pointer.

## Risks

- The correctness of every test depends on the `double_type` structure matching this initializer pattern.
- Conditional exclusion under `__PCCNECV70__` means build targets may run different conversion coverage.
- Very large and very small exponent cases are sensitive to platform floating-point parsing and rounding behavior.
- Expected end offsets are byte counts into string literals; any edit to whitespace, signs, or trailing text must update offsets.
- The source is large and repetitive, making accidental duplicate, missing, or inconsistent rows hard to detect manually.

## Test and Build Signals

- Build success requires `double_type` from `test.h` to accept this initializer list and consumers to resolve `doubles`.
- Runtime success is observed indirectly through conversion tests such as `test_strtod`, `test_strtof`, `test_atof`, and `test_atoff` in `convert.c`.
- Failure diagnostics should include the stored `__LINE__`, making malformed dataset rows traceable.
- The main signal is parser conformance for numeric prefixes and stopping positions, especially malformed inputs.
