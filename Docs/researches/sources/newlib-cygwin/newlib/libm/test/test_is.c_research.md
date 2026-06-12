# Research: sources/newlib-cygwin/newlib/libm/test/test_is.c

## Purpose

`test_is.c` verifies C character classification and case-conversion behavior for Newlib's `<ctype.h>` macros and functions. It builds expected results for character codes, then compares both macro-expanded wrappers and real function calls over fixed input ranges.

The suite entry point is `test_is`, called by `test.c` unless disabled.

## Important APIs and Data Structures

- `#include "test.h"` supplies `newfunc`, `line`, and global `inacc`.
- `<ctype.h>` supplies `isascii`, `iscntrl`, `isspace`, `isprint`, `isalnum`, `isdigit`, `isxdigit`, `isalpha`, `isupper`, `islower`, `isgraph`, `ispunct`, `tolower`, `toupper`, `toascii`, `_tolower`, and `_toupper`.
- Global expected flags include `myascii`, `mycntrl`, `myspace`, `myprint`, `myalnum`, `mydigit`, `myxdigit`, `myalpha`, `myupper`, `mylower`, `mygraph`, and `mypunct`.
- Global expected conversion values include `setascii`, `setlower`, and `setupper`.
- `test_is_single(int i)` populates all expected flags and conversion outputs for one code.
- `def_*` wrappers capture macro behavior before the later `#undef` block.

## Control Flow

`test_is_single` resets all expected values and uses a large switch over octal character constants to mark the expected classification and conversion behavior. ASCII control characters, whitespace, punctuation, digits, uppercase letters, lowercase letters, DEL, and 128-255 values are all represented.

`test_is_set` loops `i = 0; i < 255; i++`, calls a classification function, normalizes the result to boolean, populates expected values with `test_is_single`, and compares the chosen expected flag. `test_to_set` loops over a caller-provided range and compares conversion results directly.

After defining wrapper functions for macro forms, the file undefines the ctype macros so `test_is` can call both macro-captured wrappers and function symbols.

## Dependencies

- Harness state and diagnostics from `test.h` and `test.c`.
- Newlib `<ctype.h>` macro and function definitions.
- Availability of BSD/Newlib extensions `isascii`, `toascii`, `_tolower`, and `_toupper`.
- ASCII character encoding assumptions.

No files outside the listed work item were researched.

## Integration Points

`test_is` is declared in `test.h` and called from `main` in `test.c`. It emits per-API labels with `newfunc`, records each tested character code with `line`, and increments global `inacc` directly on mismatch.

It tests both macro and function behavior by using `def_*` wrappers before `#undef` and direct calls after `#undef`.

## Risks

- The expected table assumes ASCII, so EBCDIC or locale-sensitive behavior would not fit.
- Classification loops use `i < 255`, excluding code `255`; conversion loops include `0..255`.
- Results for inputs above `UCHAR_MAX` or negative values are not covered.
- Extension APIs such as `_tolower` and `_toupper` may be absent on non-Newlib targets.
- The huge switch is generated-looking and easy to corrupt manually.

## Test and Build Signals

Build success requires `<ctype.h>` to expose all tested macros and functions. Runtime success is no `wrong result` diagnostics from `test_is_set` or `test_to_set`. Failure labels distinguish macro wrappers such as `isalnum define` from direct function calls such as `isalnum function`.
