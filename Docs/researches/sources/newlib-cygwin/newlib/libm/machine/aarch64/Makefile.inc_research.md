# Research: sources/newlib-cygwin/newlib/libm/machine/aarch64/Makefile.inc

## Purpose
Declares the AArch64 machine-specific libm source list and appends it to the libm archive source set.

## Important APIs/Data Structures
The `%C%_src` make variable is the central data structure and lists 44 source files covering sqrt, scalar double/float math instruction wrappers, and fenv functions.

## Control Flow
There is no runtime control flow. During makefile processing, `%D%` and `%C%` are expanded, the file list is assigned, and `libm_a_SOURCES` is extended.

## Dependencies
Depends on the surrounding newlib make include convention for `%C%`, `%D%`, and `libm_a_SOURCES`.

## Integration Points
This file is the build integration point that puts AArch64 machine overrides into `libm.a`.

## Risks
Stale entries can omit optimized symbols or break builds if a listed source is missing. Duplicate symbols can occur if generic and machine sources are both selected incorrectly.

## Test/Build Signals
Build signal is a successful AArch64 libm build with all listed files compiled into the archive.
