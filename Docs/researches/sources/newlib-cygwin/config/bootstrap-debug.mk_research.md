# Research: sources/newlib-cygwin/config/bootstrap-debug.mk

## Purpose
`bootstrap-debug.mk` enables lightweight bootstrap checking that toggling debug information does not affect generated object code.

## Important APIs/data structures
It appends `-gtoggle` to `STAGE2_CFLAGS` and sets `do-compare` to run `$(SHELL) $(srcdir)/contrib/compare-debug $$f1 $$f2`.

## Control flow
The fragment changes only stage2 compile flags and final comparison behavior. Stage2 builds with debug toggling, then the compare phase uses a debug-aware object comparison.

## Dependencies
It depends on GCC support for `-gtoggle`, top-level stage variables, and `contrib/compare-debug`.

## Integration points
It is a `BUILD_CONFIG` fragment included by the generated top-level makefile and interacts with `do-compare` from `Makefile.tpl`.

## Risks
This mode is intentionally less thorough than `bootstrap-debug-lean`; it can miss issues that require recompilation-based comparison. It also assumes the compiler understands `-gtoggle`.

## Test/build signals
Stage2 commands should contain `-gtoggle`, and comparison should invoke `compare-debug`. A clean bootstrap compare indicates debug toggling did not alter generated code.
