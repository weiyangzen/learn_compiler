# Research: sources/newlib-cygwin/config/bootstrap-O3.mk

## Purpose
`bootstrap-O3.mk` is a bootstrap configuration fragment that forces bootstrap compiler optimization to `-O3`.

## Important APIs/data structures
The only public variable it changes is `BOOT_CFLAGS`, replacing any existing `-O%` optimization flags with `-O3`.

## Control flow
When included, the immediate assignment rewrites `BOOT_CFLAGS`. Stage defaults in the top-level make template then propagate that setting to later bootstrap stages.

## Dependencies
It depends on GNU make `filter-out` and immediate variable assignment.

## Integration points
The fragment plugs into the `BUILD_CONFIG` mechanism used by top-level GCC/newlib bootstrap builds.

## Risks
`-O3` may expose optimizer bugs or increase memory/time usage during bootstrap. It also only removes optimization switches that match `-O%`.

## Test/build signals
Compiler command lines during bootstrap should contain `-O3`. Successful stage comparison is the key signal that the higher optimization level is self-consistent.
