# Research: sources/yasm/m4/inttypes_h.m4

## Purpose
Checks for basic `<inttypes.h>` availability.

## Important APIs/Data Structures
Defines `gl_AC_HEADER_INTTYPES_H` in the older/simple form and config symbols for header presence.

## Control Flow
Uses Autoconf header/compile checks to decide whether the project can include `inttypes.h`.

## Dependencies
Autoconf and system C headers.

## Integration Points
Integrates with integer type and gettext macros.

## Risks
Risk is overlapping macro names with `inttypes.m4` variants if versions drift.

## Test/Build Signals
Signal is generated config header indicating inttypes availability.
