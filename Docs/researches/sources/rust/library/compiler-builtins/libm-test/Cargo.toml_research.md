# Research: sources/rust/library/compiler-builtins/libm-test/Cargo.toml

## Purpose

This manifest defines the `libm-test` crate, which provides operation traits, generators, wrappers, and benchmarks for libm and compiler-builtins correctness/performance testing.

## Important APIs/Data Structures

Core dependencies include `api-list-common`, `compiler_builtins`, `libm`, `libm-macros`, `rand`, `rayon`, `indicatif`, and optional `rug`, `gmp-mpfr-sys`, `musl-math-sys`, `criterion`, and `gungraun`. Features coordinate MPFR, musl, unstable floats, wall-time benchmarks, instruction-count benchmarks, and short benchmark mode.

## Control Flow

Cargo builds the test library, optional benchmarks, and a no-harness extensive test. The build script emits shared libm cfgs before source compilation.

## Dependencies

The crate depends on the compiler-builtins workspace, libm internals, generated operation macros, optional native libraries for MPFR/GMP, and optional musl math builds.

## Integration Points

It is the central testing and benchmarking library consumed by util commands, benches, and extensive test targets.

## Risks

Feature combinations are complex: defaults intentionally mirror compiler-builtins defaults, and optional native dependencies can make cross builds harder. Required-feature gates must stay aligned with benchmark files.

## Test/Build Signals

Signals are `cargo test -p libm-test`, no-harness extensive tests, and optional `cargo bench` runs with `walltime` or `icount` features.
