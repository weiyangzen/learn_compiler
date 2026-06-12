# Research: sources/newlib-cygwin/config/inttypes-pri.m4

## Purpose

`inttypes-pri.m4` checks whether `<inttypes.h>` defines usable `PRI*` format macros. It specifically detects systems where these macros exist but are not string literals, making them unusable in portable format strings.

## Important APIs and Data Structures

- `gt_INTTYPES_PRI` is the sole macro.
- It requires `gt_HEADER_INTTYPES_H`.
- `gt_cv_inttypes_pri_broken` caches the result.
- `PRI_MACROS_BROKEN` is defined when the macros are unusable.

## Control Flow

If `gt_HEADER_INTTYPES_H` found a usable `<inttypes.h>`, the macro compiles a small snippet assigning `PRId32` to a `char *`. Failure marks the PRI macros as broken. A positive broken result emits `PRI_MACROS_BROKEN`.

## Dependencies

The macro depends on a C compiler, `<inttypes.h>`, and the prior `gt_HEADER_INTTYPES_H` result. It is part of gettext's inttypes portability layer.

## Integration Points

`AM_INTL_SUBDIR` requires this macro before building gettext runtime code. C sources can use `PRI_MACROS_BROKEN` to avoid relying on bad system macros or provide replacements.

## Risks

The probe only runs when `<inttypes.h>` itself is usable, so a missing header leaves the broken-cache variable unset. It tests `PRId32` as representative of the PRI macro family; a platform with only some broken macros could evade detection.

## Test and Build Signals

Configure logs should show whether the `inttypes.h PRIxNN macros are broken`. Builds with warning-as-error format checks should not fail because of non-string PRI macros after this define is set.
