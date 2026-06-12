# Research: sources/newlib-cygwin/config/bootstrap-time.mk

## Purpose
`bootstrap-time.mk` records compiler timing information during bootstrap.

## Important APIs/data structures
It appends `-time=$(shell pwd)/time.log` to `BOOT_CFLAGS` and `TFLAGS`, directing timing output to a `time.log` file in the current build directory.

## Control flow
On inclusion, all affected bootstrap and target compile commands receive the timing flag through existing stage and target flag propagation.

## Dependencies
It depends on GCC support for the `-time=` option, GNU make `$(shell pwd)`, and write access to the build directory.

## Integration points
The fragment plugs into top-level `BUILD_CONFIG` and uses the same `BOOT_CFLAGS`/`TFLAGS` channels as other bootstrap tuning fragments.

## Risks
The shared `time.log` path can become noisy under parallel builds. Compilers that do not support `-time=` will fail or warn.

## Test/build signals
Compiler command lines should include `-time=.../time.log`, and the build directory should accumulate timing records during bootstrap.
