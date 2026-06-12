# Research: sources/newlib-cygwin/config/inttypes.m4

## Purpose

`inttypes.m4` detects whether `<inttypes.h>` exists and can be included together with `<sys/types.h>`. This supports gettext and portability code that needs fixed-width integer declarations without header conflicts.

## Important APIs and Data Structures

- `gt_HEADER_INTTYPES_H` is the only macro.
- `gt_cv_header_inttypes_h` caches the result.
- `HAVE_INTTYPES_H` is defined on success.

## Control Flow

The macro compiles a snippet including `<sys/types.h>` followed by `<inttypes.h>`. Success marks the cache as `yes` and defines `HAVE_INTTYPES_H`; failure leaves the define absent.

## Dependencies

The probe depends on a C compiler and system headers. It has no direct library dependencies.

## Integration Points

`gt_INTTYPES_PRI` and `AM_INTL_SUBDIR` rely on this result. Generated config headers expose `HAVE_INTTYPES_H` to C sources that conditionally include fixed-width integer support.

## Risks

The test checks inclusion compatibility but not completeness of all fixed-width types. Projects needing `uintmax_t` use the stricter `inttypes_h.m4`/`stdint_h.m4` probes instead.

## Test and Build Signals

Configure should report the `<inttypes.h>` check. A successful build should compile sources that include `<sys/types.h>` and `<inttypes.h>` together without duplicate type or macro conflicts.
