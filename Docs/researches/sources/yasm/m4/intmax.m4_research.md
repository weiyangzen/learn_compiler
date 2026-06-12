# Research: sources/yasm/m4/intmax.m4

## Purpose
Checks for the signed `intmax_t` type.

## Important APIs/Data Structures
Defines `gt_TYPE_INTMAX_T` and `HAVE_INTMAX_T`.

## Control Flow
Requires inttypes/stdint header checks, compiles a declaration of `intmax_t`, and defines availability on success.

## Dependencies
Autoconf compile checks plus `gl_AC_HEADER_INTTYPES_H` and `gl_AC_HEADER_STDINT_H`.

## Integration Points
Integrates integer portability with gettext and project typedef assumptions.

## Risks
Risk is header-order sensitivity on old systems.

## Test/Build Signals
Signal is configure cache `gt_cv_c_intmax_t`.
