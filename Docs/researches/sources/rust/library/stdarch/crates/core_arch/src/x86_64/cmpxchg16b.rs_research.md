# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/cmpxchg16b.rs

## Purpose

`cmpxchg16b.rs` implements the x86_64 128-bit compare-and-exchange intrinsic backed by the `cmpxchg16b` CPU feature.

## Important APIs/Data Structures

The public API is `unsafe fn cmpxchg16b(dst: *mut u128, old: u128, new: u128, success: Ordering, failure: Ordering) -> u128`. It uses `crate::sync::atomic::atomic_compare_exchange` and returns the previous memory value.

## Control Flow

The function debug-asserts 16-byte alignment, performs an atomic compare-exchange with caller-provided orderings, and normalizes both success and failure cases to the observed value by unwrapping or returning the error payload.

## Dependencies

Dependencies are `crate::sync::atomic::Ordering`, Rust atomic compare-exchange internals, `#[target_feature(enable = "cmpxchg16b")]`, and `stdarch_test::assert_instr` in tests.

## Integration Points

It is re-exported from `x86_64/mod.rs` as the stable `cmpxchg16b_intrinsic` API and provides a wider atomic operation than the standard pointer-sized atomics.

## Risks

Risks are high around unsafe pointer validity, 16-byte alignment, runtime CPU-feature availability, and correct success/failure ordering combinations. Debug alignment checks do not protect release builds.

## Test/Build Signals

Build signals include codegen recognition of `cmpxchg16b`; testing should cover matching and non-matching old values, all legal orderings, alignment handling, and feature-gated execution.
