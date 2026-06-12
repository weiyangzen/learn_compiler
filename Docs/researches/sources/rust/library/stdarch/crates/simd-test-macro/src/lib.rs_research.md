# Research: sources/rust/library/stdarch/crates/simd-test-macro/src/lib.rs

## Purpose

`simd-test-macro/src/lib.rs` implements the `#[simd_test]` procedural macro used by stdarch architecture tests.

## Important APIs/Data Structures

The exported API is the `simd_test` proc-macro attribute. Internally it parses optional `enable = "feature,..."`, reads the `TARGET` environment variable, selects the correct runtime feature-detection macro, honors skip environment variables, and handles const test functions.

## Control Flow

The macro transforms an annotated function into a normal `#[test]` wrapper. The wrapper optionally ignores skipped functions, builds a missing-feature list with `std::arch::is_*_feature_detected!`, calls the inner function only when supported, otherwise records a skip through `stdarch_test::assert_skip_test_ok`, and emits `#[target_feature]` on the inner function.

## Dependencies

Dependencies are `proc_macro2`, `quote`, `syn`, `std::env`, target-specific `std::arch` detection macros, and downstream `stdarch_test` runtime helpers.

## Integration Points

It integrates directly with tests in the x86_64 intrinsic modules, allowing hardware-specific tests to live in normal Rust test suites without unconditionally executing unsupported instructions.

## Risks

Risks include target triple parsing, feature spelling mismatches, architecture-specific detection gaps such as ARMv7 `fp16`, environment-variable skip semantics, and generated code ordering for const tests.

## Test/Build Signals

Build/test signals are successful macro expansion across x86, ARM, AArch64, RISC-V, PowerPC, LoongArch, s390x, and MIPS64 targets, plus downstream tests being skipped rather than failing on missing CPU features.
