# Research: sources/newlib-cygwin/config/bootstrap-debug-lean.mk

## Purpose
`bootstrap-debug-lean.mk` enables a lower-disk debug comparison mode that compares compiler internal state while rebuilding during stage3.

## Important APIs/data structures
It appends `-fcompare-debug=` to `STAGE2_CFLAGS` and `-fcompare-debug` to `STAGE3_CFLAGS`.

## Control flow
The fragment alters stage compile flags only. Stage2 builds establish comparison behavior, while stage3 triggers compare-debug recompilation to check that debug information generation does not change compiled code.

## Dependencies
It depends on GCC support for `-fcompare-debug` and on the bootstrap stage machinery in `Makefile.tpl`.

## Integration points
It composes with other bootstrap debug fragments, especially `bootstrap-debug-big.mk` and `bootstrap-debug-ckovw.mk`, through shared `STAGE*_CFLAGS`.

## Risks
This mode can be slower because it causes extra compilation during stage3. It may expose latent nondeterminism in compiler output or debug-option handling.

## Test/build signals
Stage2 and stage3 compiler commands should include the expected `-fcompare-debug` forms. Failures usually appear as compiler compare-debug diagnostics during stage3.
