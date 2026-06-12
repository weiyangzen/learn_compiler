# Research: sources/valgrind/none/tests/arm/filter_stderr

## Purpose
This shell script delegates ARM test stderr filtering to the parent directory's shared `filter_stderr` script.

## Important APIs/Data Structures
The file has a `#! /bin/sh` shebang and executes `../filter_stderr`. There are no local functions or data structures.

## Control Flow
When invoked, the shell starts the script and immediately runs the parent filter. Arguments are not explicitly modified by this wrapper; shell execution semantics pass control to the invoked script as written.

## Dependencies
It depends on `/bin/sh` and the existence/executability of `../filter_stderr` relative to the ARM tests directory.

## Integration Points
`arm/Makefile.am` lists this script in `dist_noinst_SCRIPTS`, making it part of the distributed test support files. ARM `.vgtest` files can use it when they need the same stderr normalization as other none tests.

## Risks
The wrapper is path-sensitive: moving the script or changing test working directories can break the relative `../filter_stderr` lookup. It does not add ARM-specific filtering, so architecture-specific stderr differences must already be handled upstream.

## Test/Build Signals
Success is silent delegation to the shared filter. Build/distribution signals come from Automake including the script in the test distribution.
