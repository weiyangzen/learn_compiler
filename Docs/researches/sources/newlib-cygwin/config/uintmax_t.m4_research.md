# Research: sources/newlib-cygwin/config/uintmax_t.m4

## Purpose

`uintmax_t.m4` ensures a usable `uintmax_t` type is available. It either trusts system `<stdint.h>`/`<inttypes.h>` declarations or defines `uintmax_t` as an unsigned C integer type.

## Important APIs and Data Structures

- `jm_AC_TYPE_UINTMAX_T` is the sole macro.
- It requires `jm_AC_HEADER_INTTYPES_H`, `jm_AC_HEADER_STDINT_H`, and sometimes `jm_AC_TYPE_UNSIGNED_LONG_LONG`.
- It defines either `HAVE_UINTMAX_T` or a replacement `uintmax_t`.

## Control Flow

The macro first checks whether either `<inttypes.h>` or `<stdint.h>` provides `uintmax_t`. If neither does, it probes for `unsigned long long` and defines `uintmax_t` as `unsigned long long` when available, otherwise `unsigned long`. If a system header provides the type, it defines `HAVE_UINTMAX_T`.

## Dependencies

It depends on the companion inttypes/stdint header probes, the unsigned-long-long type probe, and config-header define generation. It also declares `AC_PREREQ(2.13)`.

## Integration Points

Gettext and other portability code include this macro before using `uintmax_t` in C sources. Generated config headers either indicate a system type or provide a fallback typedef-like macro.

## Risks

Defining `uintmax_t` as a preprocessor replacement is a compatibility strategy for old systems and can conflict with later includes that define a real typedef. The fallback choice may be narrower than a platform's true widest integer if detection is incomplete.

## Test and Build Signals

Configure should report the prerequisite header and unsigned-long-long checks when needed. Code using `uintmax_t` should compile on systems with and without C99 integer headers.
