# Research: sources/newlib-cygwin/config/ulonglong.m4

## Purpose

`ulonglong.m4` checks whether the C compiler supports `unsigned long long`. This supports fallback integer type definitions on systems without C99 headers.

## Important APIs and Data Structures

- `jm_AC_TYPE_UNSIGNED_LONG_LONG` is the only macro.
- `ac_cv_type_unsigned_long_long` caches the result.
- `HAVE_UNSIGNED_LONG_LONG` is defined on success.

## Control Flow

The macro links a program that declares `unsigned long long`, shifts it, and performs division/modulo operations. If the program links, it defines `HAVE_UNSIGNED_LONG_LONG`.

## Dependencies

It depends on the C compiler and linker. `uintmax_t.m4` calls it only when system headers lack `uintmax_t`.

## Integration Points

The result influences whether fallback `uintmax_t` becomes `unsigned long long` or `unsigned long`. Other portability code can use `HAVE_UNSIGNED_LONG_LONG` directly.

## Risks

The probe is a link test even though most behavior is compile-time type support, so no-link configurations may need alternatives. It tests language support and basic operators, not ABI compatibility with libraries or printf formats.

## Test and Build Signals

Configure should report `for unsigned long long`. On compilers with C99 or GNU extensions it should define `HAVE_UNSIGNED_LONG_LONG`; strict legacy compilers may fall back cleanly.
