# Research: sources/newlib-cygwin/newlib/libm/test/convert.c

## Purpose

This file is a conversion-test driver. It exercises string-to-number, number-to-string, formatted output, and formatted input behavior using datasets supplied by external arrays. It validates numeric results, string results, end-pointer positions, and `errno` values through helpers from the test harness.

The top-level entry point is `test_cvt`, which runs tests for `fcvt`, `ecvt`, `gcvt`, `strtod`, `strtof`, `atof`, `atoff`, `atoi`, `atol`, `strtol`, `sprintf`, and `sscanf`.

## Important APIs and Data Structures

- `#include "test.h"` provides harness helpers such as `newfunc`, `line`, `test_mok`, `test_iok`, `test_eok`, `test_sok`, and `test_scok`.
- `<stdlib.h>` provides standard conversion APIs including `strtod`, `strtof`, `atof`, `atoi`, `atol`, and `strtol`.
- `<errno.h>` provides `errno` for error checking around integer conversion.
- `static char buffer[500]` is shared scratch space for `sprintf`, `sscanf`, `ecvtbuf`, `fcvtbuf`, and `gcvt`.
- `extern double_type doubles[]` is consumed by `test_strtod`, `test_strtof`, `test_atof`, and `test_atoff`.
- `extern int_type ints[]` is consumed by `test_atoi`, `test_atol`, and `test_strtol`.
- `extern ddouble_type ddoubles[]` is consumed by the `ecvt`, `fcvt`, and `gcvt` tests.
- `extern sprint_double_type sprint_doubles[]` and `extern sprint_int_type sprint_ints[]` are consumed by `test_sprint` and `test_scan`.

## Control Flow

The driver uses small focused test functions and iterator helpers:

- `iterate(func, name)` sets the active function name, resets `pd = doubles`, then loops while `pd->string` is present. It sets the diagnostic line from `pd->line`, calls the supplied floating conversion test, and advances.
- `int_iterate(func, name)` similarly walks `ints`, clears `errno` before each row, and runs integer conversion tests.
- `diterate(func, name)` walks `ddoubles` while `pdd->estring` is present and runs the selected `ecvt`/`fcvt`/`gcvt` test.
- `test_cvt` is the orchestrator. It runs fixed `sprintf` rounding checks, conversion-format tests, string-to-floating tests, `scanf`/`sprintf` tests, and integer conversion tests in a fixed sequence.

Individual tests compare:

- `strtod` and `strtof`: numeric value plus end-pointer offset.
- `atof` and `atoff`: numeric value only.
- `strtol`: result, `errno`, and end-pointer offset for bases 8, 10, 16, 0, and 26.
- `atoi` and `atol`: decimal result and `errno`.
- `ecvt`/`ecvtf`/`ecvtbuf`: digit string, decimal position, and sign flag.
- `fcvt`/`fcvtf`/`fcvtbuf`: digit string and metadata, with `fcvtf` compared by reconverting strings and checking float-level numeric agreement.
- `gcvt`/`gcvtf`: formatted output prefix comparison.
- `sprintf` and `sscanf`: selected formatting, parsing, round-trip, and scanset behavior.

## Dependencies

- Harness declarations and assertions from `test.h`.
- Standard C library conversion and formatting APIs.
- Non-standard or compatibility APIs visible from calls: `atoff`, `ecvtbuf`, `ecvt`, `ecvtf`, `fcvtbuf`, `fcvt`, `fcvtf`, `gcvt`, and `gcvtf`.
- External datasets: `doubles`, `ints`, `ddoubles`, `sprint_doubles`, and `sprint_ints`.

Only the listed source files were inspected; dataset definitions other than `doubles[]` in `conv_vec.c` were not researched.

## Integration Points

- `conv_vec.c` supplies the `doubles[]` table used by the floating string-conversion portion.
- Other vector files in the same test directory likely supply the integer, double-format, and sprint datasets referenced here.
- `test_cvt` is the integration entry point that the broader test harness must call.
- The iterator helpers integrate dataset line numbers into harness diagnostics with `line(...)`.
- `newfunc(...)` partitions reports by tested API name, making failures easier to attribute.

## Risks

- Several APIs under test are legacy or non-standard; declarations and availability may vary by build target.
- The file relies on global cursor pointers (`pd`, `p`, `pdd`), so tests are not reentrant.
- Shared `buffer[500]` assumes all formatted outputs under test fit within that size.
- `test_scan` uses `%d` with `long` variables in visible code, which may depend on platform ABI tolerance for varargs mismatch.
- Some string comparisons intentionally check only prefixes, so they may miss differences after the checked length.
- `errno` behavior is reset before integer tests but not before every floating conversion path.

## Test and Build Signals

- Build success requires all external datasets and conversion APIs to link.
- Runtime success is `test_cvt` completing without harness assertion failures across numeric, string, end-pointer, and `errno` checks.
- Useful failure signals include the active `newfunc` label and the dataset `line` value set before each case.
- The broadest coverage comes from combining this driver with `conv_vec.c` and the other external vector datasets.
