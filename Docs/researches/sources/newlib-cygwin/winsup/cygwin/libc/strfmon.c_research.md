# Research: sources/newlib-cygwin/winsup/cygwin/libc/strfmon.c

## Purpose

`strfmon.c` formats monetary values according to locale rules for Cygwin's `strfmon` and `strfmon_l` APIs.

## Important APIs/Data Structures

Public APIs are `strfmon` and `strfmon_l`, both backed by `vstrfmon_l`. Internal helpers include `__setup_vars`, `__calc_left_pad`, `get_groups`, and `__format_grouped_double`. Important flags represent grouping, sign placement, parentheses, currency suppression, left justification, international currency, and negative values.

## Control Flow

`vstrfmon_l` scans the format string, copies literals, parses monetary conversion flags, width, left precision, right precision, and `i` or `n` conversion type, obtains a `double`, formats the absolute value with grouping, chooses currency symbol and sign placement from `struct lconv`, emits the value with padding and optional currency/sign components, and returns the produced length. Errors set `E2BIG`, `EINVAL`, or allocation errno.

## Dependencies

Dependencies include `<locale.h>`, `<monetary.h>`, `<stdarg.h>`, `asprintf`, `localeconv_l`, Cygwin locale internals, and `xlocale_private.h` compatibility macros.

## Integration Points

This file is the locale-aware monetary formatting endpoint for libc callers. It uses Cygwin's current locale for `strfmon` and a caller-supplied locale object for `strfmon_l`.

## Risks

Risks include complex sign and spacing combinations, buffer-size arithmetic, multibyte currency symbols handled through byte strings, locale fields with `CHAR_MAX`, and dynamic allocation during formatting. `__setup_vars` uses `localeconv()` rather than the passed locale, which is important to verify for `strfmon_l` behavior.

## Test/Build Signals

Build signals are successful libc linkage with locale internals and `asprintf`. Tests should cover national and international currency, grouping suppression, custom pad characters, width and precision, parentheses, missing locale fields, small buffers, invalid formats, and `strfmon_l` with a non-current locale.
