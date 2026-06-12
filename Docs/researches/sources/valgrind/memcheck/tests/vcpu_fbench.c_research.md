# Research: sources/valgrind/memcheck/tests/vcpu_fbench.c

## Purpose

`vcpu_fbench.c` is a floating-point accuracy and performance benchmark adapted for Valgrind testing. It ray-traces an achromatic telescope objective repeatedly, then compares formatted optical aberration results with fixed reference strings.

## Important APIs/Data Structures

Important state includes `spectral_line[]`, `s[max_surfaces][5]`, `od_sa[2][2]`, global ray-tracing variables, `outarr`, `refarr`, and `testcase`. Key functions are optional internal math routines under `INTRIG`, `transit_surface()`, `trace_line()`, and `main()`.

## Control Flow

`main()` initializes spectral lines and lens surfaces, parses an optional iteration count, runs paraxial and marginal ray traces for D, C, and F light, computes aberrations, formats eight result lines, and compares them with `refarr`. In `ACCURACY` mode it loops indefinitely and reports pass-specific errors.

## Dependencies

The file uses standard C I/O, allocation, string formatting/comparison, and either local math approximations or `<math.h>` depending on `INTRIG`. It is self-contained apart from libc and compiler floating-point behavior.

## Integration Points

As a Memcheck test, it stresses translated floating-point arithmetic, libm or internal math behavior, and deterministic formatted output. The global `itercount` is intentionally visible to prevent optimizing away the workload.

## Risks

The test is sensitive to floating-point formatting, math-library differences, and compiler optimization. Reference strings are exact, so small numeric drift becomes a failure. The internal trig path shadows standard names with macros and must compile cleanly across toolchains.

## Test/Build Signals

Successful output ends with `No errors in results.` in normal mode. Error reports show expected and received lines with caret markers. Build signals include successful compilation with the configured `INTRIG`, `ITERATIONS`, and optional `ACCURACY` settings.
