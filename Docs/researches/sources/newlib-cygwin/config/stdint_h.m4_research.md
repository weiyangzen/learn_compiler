# Research: sources/newlib-cygwin/config/stdint_h.m4

## Purpose

`stdint_h.m4` checks whether `<stdint.h>` exists and declares `uintmax_t`. It is a gettext portability helper used before deciding whether a fallback `uintmax_t` typedef is necessary.

## Important APIs and Data Structures

- `jm_AC_HEADER_STDINT_H` is the only macro.
- `jm_ac_cv_header_stdint_h` caches the result.
- `HAVE_STDINT_H_WITH_UINTMAX` is defined on success.

## Control Flow

The macro compiles a program including `<stdint.h>` and declaring a `uintmax_t`. Success defines `HAVE_STDINT_H_WITH_UINTMAX`; failure leaves fallback type logic to other macros.

## Dependencies

It depends on a C compiler and the system `<stdint.h>`. `uintmax_t.m4` requires this macro alongside the `<inttypes.h>` check.

## Integration Points

The result feeds `jm_AC_TYPE_UINTMAX_T`, which either trusts system headers or defines `uintmax_t` manually. Generated config headers make the availability visible to C sources.

## Risks

The macro only checks `uintmax_t`, not the full C99 fixed-width type set. A system may pass this probe while still needing the broader generated header from `stdint.m4`.

## Test and Build Signals

Configure should report whether `<stdint.h>` with `uintmax_t` is available. On success, code should compile using system `uintmax_t` without a replacement typedef.
