# Research: sources/yasm/m4/uintmax_t.m4

## Purpose
Provides fallback definition logic for `uintmax_t`.

## Important APIs/Data Structures
Defines `gl_AC_TYPE_UINTMAX_T`, `uintmax_t`, and/or `HAVE_UINTMAX_T`.

## Control Flow
Requires inttypes/stdint checks; if neither header provides `uintmax_t`, checks unsigned long long and defines `uintmax_t` to either `unsigned long long` or `unsigned long`.

## Dependencies
Autoconf, integer header macros, and unsigned long long probe.

## Integration Points
Integrates portable integer formatting and arithmetic support.

## Risks
Risk is fallback type being too narrow for a platform with a wider native maximum integer type.

## Test/Build Signals
Signal is generated config defining `HAVE_UINTMAX_T` or fallback typedef macro.
