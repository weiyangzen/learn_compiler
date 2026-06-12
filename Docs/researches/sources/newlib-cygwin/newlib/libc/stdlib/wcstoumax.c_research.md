# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstoumax.c

## Purpose
Converts wide strings to `uintmax_t` with public, locale-specific, and reentrant entry points.

## Important APIs/Data Structures
`_wcstoumax_l`, `_wcstoumax_r`, `wcstoumax_l`, and `wcstoumax`; key data are `uintmax_t`, `UINTMAX_MAX`, `_REENT_ERRNO`, and `locale_t`.

## Control Flow
The parser skips wide whitespace, handles sign and hexadecimal prefixes, selects a default base, rejects bases outside 2..36 through the no-conversion path, accumulates digits, and detects overflow using cutoff/cutlim.

## Dependencies
Includes FreeBSD ID support, errno, inttypes/stdint, wide character classification, reentrancy, and locale headers; uses `iswspace_l` and current locale lookup.

## Integration Points
The `_r` API accepts an explicit reentrancy pointer; public APIs use `_REENT` unless `_REENT_ONLY` is defined.

## Risks
Invalid base sets `EINVAL` through the no-conversion label, overflow sets `ERANGE`, and unsigned negation behavior must match C library expectations.

## Test/Build Signals
Exercise invalid bases, no digits, prefix handling, maximum values, overflow, negative values, end pointer updates, and locale whitespace.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/stdlib/wcstoumax.c` from work item `group_006663`. The source has 157 line(s); extracted symbols: `_wcstoumax_l`, `_wcstoumax_r`, `wcstoumax_l`, `wcstoumax`.
