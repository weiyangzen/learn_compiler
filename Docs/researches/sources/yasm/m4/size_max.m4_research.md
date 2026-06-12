# Research: sources/yasm/m4/size_max.m4

## Purpose
Ensures a usable `SIZE_MAX` definition exists.

## Important APIs/Data Structures
Defines `gl_SIZE_MAX` and may define `SIZE_MAX` numerically.

## Control Flow
Checks existing `SIZE_MAX`; if absent, computes high/low decimal pieces from `(size_t)0 - 1` style expressions and emits an appropriate suffix.

## Dependencies
Autoconf computation macros, `stddef.h`, `stdint.h`, and limits headers.

## Integration Points
Integrates safe allocation/size arithmetic helpers with platform limits.

## Risks
Risk is assumptions about `size_t` not wider than `unsigned long` on very unusual platforms.

## Test/Build Signals
Signal is generated config with a valid `SIZE_MAX` definition.
