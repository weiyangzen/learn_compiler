# Research: sources/newlib-cygwin/config/dfp.m4

## Purpose
`config/dfp.m4` handles the `--enable-decimal-float` configure option and chooses whether decimal floating point support is enabled for a target.

## Important APIs/data structures
It defines `GCC_AC_ENABLE_DECIMAL_FLOAT([target triplet])`. The main variable is `enable_decimal_float`, with accepted values `yes`, `no`, `bid`, and `dpd`; it is exported via `AC_SUBST`.

## Control flow
The macro parses the user option, validates explicit values, and otherwise selects defaults from target patterns. Supported defaults include common Linux, GNU, MinGW, Cygwin, and selected embedded x86 targets; unsupported targets warn and default to `no`.

## Dependencies
It depends on Autoconf option parsing and a target triplet argument. Actual compiler/library support is checked elsewhere by the build that consumes the substituted value.

## Integration points
GCC or runtime-library configure scripts use the substituted setting to select decimal floating point code paths and ABI format choices.

## Risks
The target allowlist can become stale. Explicit `yes`, `bid`, or `dpd` can request support that later build stages cannot satisfy for a given target.

## Test/build signals
Configure output and generated makefiles should contain the selected `enable_decimal_float` value. Invalid option values cause an immediate `AC_MSG_ERROR`.
