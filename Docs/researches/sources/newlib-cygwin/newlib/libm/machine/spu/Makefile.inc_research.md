# Research: sources/newlib-cygwin/newlib/libm/machine/spu/Makefile.inc

## Purpose
This makefile fragment registers SPU-specific libm and fenv source files with the newlib libm archive. It is the build manifest for the SPU machine directory.

## Important APIs/Data Structures
The fragment defines `%C%_src` and appends it to `libm_a_SOURCES`. It lists 125 source files, including fenv wrappers, integer rounding helpers, elementary math functions, and wrapper math functions.

## Control Flow
The file has simple makefile control flow: assign the continued source list and append it into the global library source variable. The surrounding build system decides when this SPU fragment is active.

## Dependencies
It depends on `%C%` and `%D%` substitution in the newlib build. The named `.c` files in turn depend heavily on SPU headers and SPU intrinsics, but this fragment's direct job is source registration.

## Integration Points
`libm_a_SOURCES += $(%C%_src)` connects the SPU machine implementation to the final `libm.a`. The fenv entries and math wrappers in the listed source set are expected to be reachable through this manifest when building for SPU.

## Risks
Because the list is explicit, adding a new SPU implementation without updating this file leaves it out of the archive. Conversely, stale entries break the SPU build. Header-only implementations also rely on the matching `.c` wrapper being present here.

## Test/Build Signals
The main signal is a successful SPU libm build in which every `%D%/...` entry resolves and compiles. Archive inspection should show the SPU fenv and math symbols contributed from the sources in `%C%_src`.
