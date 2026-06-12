# Research: sources/valgrind/perf/ffbench.c

## Purpose

`ffbench.c` is a two-dimensional Fast Fourier Transform benchmark based on John Walker's FFT benchmark. In this repository it acts as a Valgrind floating-point performance fixture, exercising dense array traversal, trigonometric calls, repeated complex-number transforms, and a deterministic post-run correctness check.

The default workload uses `double`, a `256x256` complex matrix, and `20` forward/inverse FFT passes.

## Important APIs/Data Structures

- `fourn(Float data[], int nn[], int ndim, int isign)`: multi-dimensional FFT routine adapted from Numerical Recipes. It performs bit-reversal reordering and Danielson-Lanczos butterfly stages for each dimension.
- `main()`: allocates the FFT buffer, initializes a cross-hatch real-valued pattern, runs forward and inverse transforms repeatedly, scales the final values, and validates them.
- `Float`: macro-defined floating-point type, defaulting to `double`.
- `Asize` and `Passes`: compile-time defaults for matrix edge length and number of FFT/inverse cycles.
- `nsize[]`: one-based dimension vector passed to `fourn`.
- `fdata`: heap-allocated complex array. Real and imaginary parts are addressed with local `Re(x,y)` and `Im(x,y)` macros using one-based offsets expected by `fourn`.

## Control Flow

`main` computes the total element count and allocation size, initializes `nsize[1]` and `nsize[2]`, and allocates a single contiguous data buffer. It zeroes the buffer, then sets real components to `128.0` where either coordinate has low nibble `8`.

For each pass, it calls `fourn(..., isign = 1)` to transform the image to the frequency domain, then calls `fourn(..., isign = -1)` to back-transform it. After all passes, it scans the real and imaginary values to compute extrema and derives a linear map from the real range to `0..255`. It then checks every matrix cell against the original cross-hatch pattern and reports either no errors or the count of mismatches.

If `CAPOUT` is defined, it additionally writes `fft.cap` as a CA Lab pattern file for debugging incorrect transforms.

## Dependencies

The benchmark includes `stdio.h`, `stdlib.h`, `math.h`, and `string.h`. Runtime dependencies are libc allocation, memory initialization, formatted output, and `sin` from libm. The FFT implementation is otherwise local and standalone.

## Integration Points

The file is intended to compile as a standalone benchmark executable. Compile-time knobs are `Float`, `Asize`, `Passes`, `DEBUG`, and `CAPOUT`. Benchmark harnesses can use stdout as the integration signal: successful runs print `<passes> passes. No errors in results.`

## Risks

`fourn` uses one-based indexing conventions while C arrays are zero-based, which explains the extra allocation element and the `Re`/`Im` macro offsets. Changes to allocation sizing or index formulas can easily introduce out-of-bounds accesses. The correctness check maps floating-point values to integers, so compiler or platform floating-point differences can become visible as mismatches. Large `Asize` values increase memory use quadratically and may overflow `long`-based size calculations on narrow targets.

## Test/Build Signals

A normal successful run prints `20 passes. No errors in results.` with default constants. Builds commonly require linking the math library, for example with `-lm`, because `fourn` calls `sin`. Defining `DEBUG` adds summary extrema output; defining `CAPOUT` should create `fft.cap`.
