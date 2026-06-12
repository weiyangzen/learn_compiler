# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_add.rs

## Purpose

This Criterion benchmark compares compiler-builtins floating-point addition intrinsics with system symbols and selected inline assembly implementations.

## Important APIs/Data Structures

The file uses the shared `float_bench!` macro for `add_f32`, `add_f64`, and cfg-gated `add_f128`. Intrinsics include `add::__addsf3`, `add::__adddf3`, and `add::__addtf3` or PowerPC `__addkf3`.

## Control Flow

Each macro invocation generates correctness checks over fuzzed inputs and benchmark groups for compiler-builtins, system symbols, and assembly when available. `float_add` creates a `Criterion` instance, runs f32/f64 benches unconditionally, and runs f128 when `f128_enabled` is set. `criterion_main!` provides the bench entry point.

## Dependencies

Dependencies are `builtins_test::float_bench`, `compiler_builtins::float::add`, Criterion, target cfgs, and inline assembly for x86_64 (`addss`, `addsd`) and aarch64 (`fadd`).

## Integration Points

It integrates with `builtins-test/Cargo.toml` as bench `float_add` requiring the `walltime` feature and with build-script cfgs that decide f128 availability. The shared macro handles test vector generation and comparison policy.

## Risks

Assembly snippets must match Rust ABI/register constraints and floating-point semantics. f128 symbols vary by target, especially PowerPC aliases and platforms where system f128 is unavailable. Benchmark results can be noisy if correctness skips hide known system-symbol issues.

## Test/Build Signals

Successful compilation under `walltime` and a passing benchmark startup indicate system symbols and cfgs are coherent. Assertion failures before timing indicate compiler-builtins output diverged from system or assembly references for generated inputs.
