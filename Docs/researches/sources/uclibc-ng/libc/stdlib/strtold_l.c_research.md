# Research: sources/uclibc-ng/libc/stdlib/strtold_l.c

## Purpose

`sources/uclibc-ng/libc/stdlib/strtold_l.c` builds the `strtold_l` floating-point conversion routine for locale-aware narrow string input by selecting the matching block in `_strtod.c`.

## Important APIs and Data Structures

The exported API is `strtold_l`, returning `long double` and using the selected `_strtod.c` scanner for sign handling, decimal and exponent parsing, special values, end-pointer reporting, and range errors. The only local data is selector macro `L_strtold_l`.

## Control Flow

The wrapper defines `L_strtold_l` and includes `_strtod.c`. Conditional compilation emits only the requested conversion variant; runtime control flow lives in the shared floating parser selected by that macro.

## Dependencies

Direct dependency: `"_strtod.c"` The generated object also depends on the numeric, locale, and wide-character configuration used inside `_strtod.c` for this variant.

## Integration Points

It integrates with uClibc's stdlib conversion family, where narrow, wide, and locale-specific conversion entry points share one implementation file but are compiled as separate objects.

## Risks

Risks include mismatched selector names, inconsistent locale gates, and subtle range or NaN/Inf parsing regressions introduced in the shared `_strtod.c` body that affect multiple wrappers at once.

## Test and Build Signals

Signals are stdlib object compilation plus conversion tests for decimal, hexadecimal if supported by configuration, whitespace, signs, overflow, underflow, invalid input, and locale decimal separators for `_l` variants.
