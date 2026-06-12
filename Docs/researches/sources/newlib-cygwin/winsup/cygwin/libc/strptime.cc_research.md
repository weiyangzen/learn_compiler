# Research: sources/newlib-cygwin/winsup/cygwin/libc/strptime.cc

## Purpose

`strptime.cc` parses date and time strings into `struct tm`, including locale names, GNU extensions, era formats, alternate digits, and timezone names.

## Important APIs/Data Structures

Public APIs are `strptime` and `strptime_l`, with `_strptime` as a weak alias. Internal data structures are `era_info_t` and `alt_digits_t`. Helpers include `get_era_info`, `free_era_info`, `get_alt_digits`, `free_alt_digits`, `find_alt_digits`, `is_leap_year`, `first_day`, `__strptime`, `__conv_num`, and `find_string`.

## Control Flow

`__strptime` walks format and input together, consumes whitespace, handles literal and recursive composite conversions, parses numeric fields with optional alternate digits, resolves locale weekday/month/AM-PM strings, parses era modifiers, applies epoch seconds for `%s`, handles GMT and local timezone names, and fills derived `tm_yday`, `tm_mday`, `tm_mon`, or `tm_wday` when enough date fields are known. Public wrappers allocate and free era/alternate-digit caches around the recursive parser.

## Dependencies

Dependencies include `winsup.h`, Cygwin locale internals, `<sys/localedef.h>`, `<time.h>`, `<tzfile.h>`, locale-aware character and numeric functions, `_DAYS_BEFORE_MONTH`, `localtime_r`, `tzset`, `tzname`, and optional extra `struct tm` members.

## Integration Points

This file is the libc parser counterpart to locale time formatting. It integrates generated locale era and alternate digit data through Cygwin's time locale structures.

## Risks

Risks include recursive format parsing, partial field combinations, era bounds, alternate-digit longest-match behavior, two-digit year rules, timezone side effects, and width handling for POSIX formats. Parser state is local, but locale data and timezone globals can affect results.

## Test/Build Signals

Build signals are successful C++ compilation with locale and time internals. Tests should cover locale month and weekday names, `%F` width, `%s`, `%z` absence if unsupported, `%Z`, `%E*` era forms, `%O*` alternate digits, AM/PM hour adjustment, leap-year yday derivation, and invalid field ranges.
