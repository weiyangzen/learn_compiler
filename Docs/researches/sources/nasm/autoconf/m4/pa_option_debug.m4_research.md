# Research: sources/nasm/autoconf/m4/pa_option_debug.m4

## Purpose
Defines configure behavior for debug symbols and debug-optimized builds.

## Important APIs/data structures
Defines `PA_OPTION_DEBUG(with_debug, without_debug)`.

## Control flow
Uses `PA_ARG_DISABLED(gdb, ...)` to choose `-ggdb3` or `-g3`, then `PA_ARG_ENABLED(debug, ...)` to add `-Og` or `-O0` and run caller hooks.

## Dependencies
Depends on `PA_ARG_DISABLED`, `PA_ARG_ENABLED`, and `PA_ADD_LANGFLAGS`.

## Integration points
Called early in `configure.ac` before normal warning and optimization probes.

## Risks
Debug flag availability varies; selected flags can affect later configure checks and generated binary optimization.

## Test/build signals
Configure with default, `--disable-gdb`, and `--enable-debug` should show accepted debug flags and complete builds.
