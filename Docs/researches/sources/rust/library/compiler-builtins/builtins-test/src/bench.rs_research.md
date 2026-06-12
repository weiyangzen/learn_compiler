# Research: sources/rust/library/compiler-builtins/builtins-test/src/bench.rs

## Purpose

This module provides shared infrastructure for the float benchmark suite: skip policies, benchmark generation, correctness checks, and test-vector generation.

## Important APIs/Data Structures

Constants `CHECK_ITER_ITEMS` and `BENCH_ITER_ITEMS` size correctness and timing inputs. `skip_sys_checks` and `skip_asm_checks` decide when comparisons should run. The exported `float_bench!` macro generates extern bindings, wrapper functions, optional assembly implementations, correctness loops, and Criterion benchmark groups. Trait `TestIO` defines `make_testvec` and `check_eq`, with macro-generated implementations for floats, integers, pairs, and mixed `(float, int)` inputs.

## Control Flow

Each benchmark file invokes `float_bench!` with a name, signature, compiler-builtins function, system symbol, availability cfg, optional equality override, and optional assembly blocks. Generated code creates fuzzed test vectors, validates compiler-builtins against references unless skipped, builds a Criterion group, and benchmarks each available implementation over a smaller benchmark vector.

## Dependencies

The module depends on `alloc::vec::Vec`, `core::cell::RefCell`, `compiler_builtins::support::Float`, `paste` through macro expansion, Criterion in generated benchmark code, and fuzz helpers from the `builtins-test` crate such as `fuzz`, `fuzz_2`, `fuzz_float`, and `fuzz_float_2`.

## Integration Points

All float benchmark files under `builtins-test/benches` depend on this module. It connects target cfgs emitted by `build.rs` with actual benchmark availability and shared correctness behavior. It also hides PowerPC alias selection through macro coalescing helpers.

## Risks

Because this macro generates unsafe extern calls and assembly wrappers, a wrong signature in a benchmark invocation can cause undefined behavior. Skip lists can mask real regressions if not kept narrow. Test vector sizes balance coverage and runtime; too few inputs may miss edge cases, while too many slow benchmarks.

## Test/Build Signals

Successful benchmark compilation validates macro expansion for all invoked signatures. Runtime assertion success before Criterion timing is the key correctness signal. Benchmark groups appearing for compiler-builtins, system, and assembly implementations confirm cfg and availability handling.
