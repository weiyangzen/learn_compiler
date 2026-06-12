# Research: sources/newlib-cygwin/config/bootstrap-lto-noplugin.mk

## Purpose
`bootstrap-lto-noplugin.mk` enables LTO in bootstrap stages for hosts that do not support linker plugins.

## Important APIs/data structures
It appends `-flto=jobserver -frandom-seed=1 -ffat-lto-objects` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and appends `-fno-lto` to `STAGEprofile_CFLAGS`.

## Control flow
Inclusion changes compile flags for later bootstrap stages. Fat LTO objects retain native object code so archive/link workflows can function without plugin-enabled `ar`/linker integration.

## Dependencies
It depends on GCC LTO support, GNU make jobserver-aware LTO, and deterministic random seeds for comparison stability.

## Integration points
It is selected through `BUILD_CONFIG` and complements the top-level bootstrap stages without changing archive tool variables.

## Risks
LTO can substantially increase memory and build time. Without plugins, behavior relies on fat objects, which may not match slim-LTO coverage.

## Test/build signals
Stage2/stage3 commands should include `-flto=jobserver` and `-ffat-lto-objects`. Successful bootstrap comparison verifies reproducibility under non-plugin LTO.
