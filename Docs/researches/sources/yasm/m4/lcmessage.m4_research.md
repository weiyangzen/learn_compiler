# Research: sources/yasm/m4/lcmessage.m4

## Purpose
Checks for `LC_MESSAGES` locale category support.

## Important APIs/Data Structures
Defines `gt_LC_MESSAGES` and `HAVE_LC_MESSAGES` where available.

## Control Flow
Compiles/preprocesses locale header usage and emits a config define when `LC_MESSAGES` is supported.

## Dependencies
Autoconf checks and locale headers.

## Integration Points
Integrates gettext message localization with platform locale capabilities.

## Risks
Risk is partial locale support differing between compile and runtime.

## Test/Build Signals
Signal is config define for `HAVE_LC_MESSAGES`.
