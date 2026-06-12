# Research: sources/newlib-cygwin/newlib/libm/common/nanl.c

## Purpose
`nanl.c` supplies the long-double quiet NaN constructor for same-format targets and for GCC targets that provide a built-in long-double NaN.

## Important APIs/Data Structures
The public API is `long double nanl(const char *tagp)`. Under `_LDBL_EQ_DBL`, it delegates to `nan(tagp)`. Under `__GNUC_PREREQ(3, 3)`, it returns `__builtin_nanl("")`.

## Control Flow
The preprocessor selects one of two implementations. The `_LDBL_EQ_DBL` path forwards the caller's tag string to `nan`; the GCC built-in path ignores `tagp` and constructs a default quiet NaN.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, `__GNUC_PREREQ`, `nan`, and compiler support for `__builtin_nanl`.

## Integration Points
`nanl` is listed in the common long-double source list and supplies the public NaN-construction API.

## Risks
The GCC built-in path ignores the tag payload, so payload-sensitive behavior differs from `nan(tagp)`. Targets without `_LDBL_EQ_DBL` and without the GCC built-in path need another implementation or no symbol is emitted.

## Test/Build Signals
Tests should verify that `nanl` returns a NaN, compare tag behavior where supported, and check symbol presence across `_LDBL_EQ_DBL` and GCC configurations.
