# Research: sources/newlib-cygwin/config/inttypes_h.m4

## Purpose

`inttypes_h.m4` performs a stricter `<inttypes.h>` check than `inttypes.m4`: it verifies that the header can coexist with `<sys/types.h>` and declares `uintmax_t`. This supports portability code that needs the widest unsigned integer type.

## Important APIs and Data Structures

- `jm_AC_HEADER_INTTYPES_H` is the only macro.
- `jm_ac_cv_header_inttypes_h` caches the result.
- `HAVE_INTTYPES_H_WITH_UINTMAX` is defined on success.

## Control Flow

The macro compiles a program including `<sys/types.h>` and `<inttypes.h>`, then declares a `uintmax_t` variable. If compilation succeeds, it defines `HAVE_INTTYPES_H_WITH_UINTMAX`.

## Dependencies

It depends on a C compiler and the system `sys/types.h` and `inttypes.h` headers. `uintmax_t.m4` requires this macro before deciding whether to provide a fallback `uintmax_t`.

## Integration Points

The macro feeds `jm_AC_TYPE_UINTMAX_T`, which chooses between using system `uintmax_t` and defining a replacement. Generated config headers expose the result to gettext-derived portability code.

## Risks

The macro only checks `uintmax_t`, not all C99 integer typedefs. A header may pass here while still lacking other types required by generated `stdint` code.

## Test and Build Signals

Configure should report whether `<inttypes.h>` with `uintmax_t` is available. Builds should not need a local `uintmax_t` typedef when the define is present.
