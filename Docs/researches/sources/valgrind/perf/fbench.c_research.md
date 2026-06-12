# Research: sources/valgrind/perf/fbench.c

## Purpose

`fbench.c` is John Walker's floating-point ray tracing benchmark, carried here as a Valgrind performance fixture. It stresses floating-point arithmetic, trigonometric operations, square root, formatted output, and accuracy-sensitive control flow by repeatedly tracing rays through a four-surface achromatic telescope objective and comparing the final formatted results against known reference strings.

The file defaults to `INTRIG`, so it uses local implementations of `sin`, `cos`, `tan`, `sqrt`, `atan`, `atan2`, and `asin` rather than libc math. That makes the benchmark more about Valgrind's handling of generated floating-point code than about platform math-library calls.

## Important APIs/Data Structures

- `main(int argc, char* argv[])`: parses an optional iteration count, initializes spectral lines and lens surfaces, runs the benchmark loop, formats eight result lines, and compares them with `refarr`.
- `trace_line(int line, double ray_h)`: traces one ray through all configured optical surfaces for a selected spectral line.
- `transit_surface()`: advances global ray state across the current surface, using either paraxial approximations or full trigonometric refraction.
- Intrinsic math replacements under `#ifdef INTRIG`: local polynomial/rational approximations and Newton iteration for trig and square root.
- `testcase[4][4]`: four optical surface definitions: radius, index, dispersion, and thickness.
- `spectral_line[9]`: wavelength constants for named spectral lines.
- `s[max_surfaces][5]`: one-based working table for optical surface properties.
- `od_sa[2][2]`: stores object distance and axis slope for marginal and paraxial traces.
- `outarr[8][80]` and `refarr[]`: formatted result buffer and exact expected output strings.

## Control Flow

Startup initializes spectral-line constants, optionally accepts a positive iteration count, and copies `testcase` into the global `s` surface table. The main benchmark loop runs `niter` iterations unless `ACCURACY` is defined, in which case it loops forever and validates every pass.

Each iteration traces the D spectral line twice: once with `paraxial = 0` and once with `paraxial = 1`. It then traces marginal rays for C and F lines. The resulting object distances and angles feed three computed aberrations: longitudinal spherical aberration, offense against sine condition, and axial chromatic aberration.

After the benchmark loop, `main` formats the final measurements with fixed precision and compares each line against `refarr`. A mismatch prints the expected and received lines plus caret markers for differing characters; success prints `No errors in results.`

## Dependencies

The file includes `stdio.h`, `stdlib.h`, and `string.h`; it includes `math.h` only when `INTRIG` is not defined. Its hot path is intentionally global-state-heavy and self-contained. External dependencies are limited to libc I/O, conversion, memory/string routines, and process exit.

## Integration Points

This is designed as a standalone executable in Valgrind's `perf` area. It integrates with benchmark runners through its command-line iteration count and through deterministic stdout signals. It also has compile-time switches: `INTRIG` selects local math, `ITERATIONS` changes the default run length, and `ACCURACY` changes the run into an infinite accuracy checker.

## Risks

The correctness check is string-exact, so small floating-point formatting differences can be reported as severe errors even when numerically tiny. The code relies on global mutable optical state, one-based indexing in several arrays, and legacy C assumptions. In `INTRIG` mode, local math functions shadow standard names through macros, which can surprise maintainers. The default `ITERATIONS` value is high enough to be expensive under instrumentation.

## Test/Build Signals

Expected successful execution ends with `No errors in results.` after printing benchmark setup text. Supplying a negative or invalid iteration argument prints usage. A build normally needs no `-lm` in default `INTRIG` mode, but may need the math library if compiled without `INTRIG`.
