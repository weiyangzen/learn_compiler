# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/rdrand.rs

## Purpose

`rdrand.rs` wraps x86_64 hardware random number instructions RDRAND and RDSEED.

## Important APIs/Data Structures

The public APIs are `_rdrand64_step(val: &mut u64) -> i32` and `_rdseed64_step(val: &mut u64) -> i32`. Extern functions return `(u64, i32)` pairs from `llvm.x86.rdrand.64` and `llvm.x86.rdseed.64`.

## Control Flow

Each wrapper calls the LLVM intrinsic, stores the generated value into the caller's mutable reference, and returns the success flag. The APIs are target-feature-gated separately for `rdrand` and `rdseed`.

## Dependencies

Dependencies are LLVM random-instruction intrinsics, `extern "unadjusted"` ABI, target features, and `stdarch_test::assert_instr` in tests.

## Integration Points

The module is re-exported from `x86_64/mod.rs` as part of stable x86 intrinsics and exposes hardware RNG instructions in the standard architecture namespace.

## Risks

Risks include nondeterministic output, retry semantics left to callers, feature detection requirements, and external test environments where hardware or emulation may not support the instruction reliably.

## Test/Build Signals

Build signals are successful extern ABI compilation and instruction assertions for `rdrand` and `rdseed`; functional tests should focus on flag/value plumbing rather than deterministic values.
