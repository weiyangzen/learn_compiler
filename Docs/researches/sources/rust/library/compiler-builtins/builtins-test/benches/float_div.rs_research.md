# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_div.rs

## Purpose

This Criterion benchmark compares compiler-builtins floating-point division intrinsics with system symbols and selected hardware assembly.

## Important APIs/Data Structures

The file defines `div_f32`, `div_f64`, and cfg-gated `div_f128` through `float_bench!`. Compiler-builtins functions include `div::__divsf3`, `div::__divdf3`, and `div::__divtf3` or PowerPC `__divkf3`.

## Control Flow

Generated benchmark functions validate compiler-builtins results on fuzzed vectors, then benchmark compiler-builtins, system, and assembly implementations. `float_div` runs f32/f64 benches and conditionally f128, then `criterion_main!` exposes the entry point.

## Dependencies

Dependencies are Criterion, `builtins_test::float_bench`, `compiler_builtins::float::div`, system runtime symbols, and inline assembly for x86_64 (`divss`, `divsd`) and aarch64 (`fdiv`).

## Integration Points

It is registered as bench `float_div` behind the `walltime` feature. It shares cfg and skip behavior with other float benches through `builtins-test/src/bench.rs` and `builtins-test/build.rs`.

## Risks

Division semantics around NaN, signed zero, infinities, and f128 support are target-sensitive. Assembly correctness depends on register constraints and instruction behavior. System f128 availability varies, so cfgs must remain accurate.

## Test/Build Signals

Successful build and pre-benchmark checks signal symbol availability and semantic agreement for generated inputs. Runtime benchmark output provides wall-time comparisons but should be interpreted with normal Criterion noise.
