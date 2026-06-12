# Research: sources/newlib-cygwin/config/bootstrap-debug-big.mk

## Purpose
`bootstrap-debug-big.mk` performs debug-insensitivity checking by generating final instruction dumps in stage2 and stage3 and preserving them for comparison.

## Important APIs/data structures
It appends `-fdump-final-insns` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and overrides `do-compare` to run `$(SHELL) $(srcdir)/contrib/compare-debug $$f1 $$f2`.

## Control flow
The fragment changes compile flags before stage builds and redirects final comparison to the debug comparison helper. Unlike lean mode, it trades disk space for avoiding extra recompilation during stage3.

## Dependencies
It depends on GCC support for `-fdump-final-insns`, the `contrib/compare-debug` script, and make variables `srcdir`, `SHELL`, `f1`, and `f2`.

## Integration points
It plugs into the top-level bootstrap compare pipeline through `do-compare` and stage CFLAGS.

## Risks
Dump files can consume substantial disk space. The comparison is only as accurate as `compare-debug` and the dump content selected by GCC.

## Test/build signals
Stage2 and stage3 builds should emit final-insns dumps. `make compare` should call `contrib/compare-debug` rather than a plain object comparison.
