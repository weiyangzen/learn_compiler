# Research: sources/newlib-cygwin/newlib/libm/test/Makefile.inc

## Purpose
automake fragment listing the libm test harness sources, generated vector files, and link inputs for the optional math test program.

## Important APIs/Data Structures
- The important make variables are `%C%_test_SOURCES`, `%C%_test_LDADD`, `EXTRA_PROGRAMS`, and the commented `check_PROGRAMS` hook.

## Control Flow
The fragment leaves the test binary out of default `check_PROGRAMS`, registers it under `EXTRA_PROGRAMS`, enumerates the harness and vector source files in `%C%_test_SOURCES`, and links against `libm.a` and `libc.a`.

## Dependencies
- No external includes are visible in this file; its dependencies are the build context and declarations supplied by adjacent newlib headers.

## Integration Points
- Participates in the `newlib/libm/test` harness rather than libm runtime code.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- Because the test program is disabled from default checks, regressions may be missed unless maintainers explicitly build/run `%D%/test`.

## Test/Build Signals
- Source size: 85 lines; report generated from this requested file only.
- Build signal is the automake source list and `%C%_test_LDADD = $(CRT0) libm.a libc.a`; default check execution is intentionally commented out.
