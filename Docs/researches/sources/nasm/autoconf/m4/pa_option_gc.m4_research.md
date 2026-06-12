# Research: sources/nasm/autoconf/m4/pa_option_gc.m4

## Purpose
Adds optional compiler/linker flags for dead-code garbage collection, enabled by default.

## Important APIs/data structures
Defines `PA_OPTION_GC`.

## Control flow
`PA_ARG_DISABLED(gc, ...)` leaves flags off when disabled; otherwise probes and adds `-Wl,--as-needed`, `-ffunction-sections`, `-fdata-sections`, and `-Wl,--gc-sections`.

## Dependencies
Depends on `PA_ARG_DISABLED`, `PA_ADD_LDFLAGS`, and `PA_ADD_LANGFLAGS`.

## Integration points
Called in `configure.ac` after common attribute probes.

## Risks
Primarily designed for GCC/ELF-style toolchains; unsupported linkers must reject flags cleanly during probing.

## Test/build signals
Default configure should add only accepted section/GC flags; `--disable-gc` should skip them.
