# Research: sources/nasm/autoconf/m4/pa_prog_cc.m4

## Purpose
Wraps `AC_PROG_CC` with NASM-specific default includes and optional CFLAGS probing.

## Important APIs/data structures
Defines one-shot macro `PA_PROG_CC`.

## Control flow
Requires `AC_PROG_CC`, enables system extensions, appends an `extern int main(void);` declaration to `ac_includes_default`, and calls `PA_FIND_FLAGS(CFLAGS, ...)` for candidate C standard flags.

## Dependencies
Uses `AC_REQUIRE`, `AC_USE_SYSTEM_EXTENSIONS`, and `PA_FIND_FLAGS`.

## Integration points
Called early in `configure.ac` to choose the C compiler and C standard mode.

## Risks
The comment notes that `AC_CHECK_HEADERS_ONCE` can expand before flags are probed. Adding `main` to default includes is unusual but intentional to survive `-Werror`.

## Test/build signals
Configure should find a C compiler, choose one of the candidate standards, and avoid prototype warnings in later probes.
