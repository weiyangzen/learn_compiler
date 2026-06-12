# Research: sources/rust/library/portable-simd/crates/test_helpers/src/subnormals.rs

## Purpose
Normalizes expected values for targets that flush floating-point subnormal inputs or outputs during SIMD operations.

## Important APIs/Data Structures
Defines trait `FlushSubnormals` with default identity behavior, float implementations for `f16`, `f32`, and `f64`, integer and pointer identity impls, target-specific `in_buggy_qemu`, `flush_in`, and `flush` functions.

## Control Flow
Float `flush` detects target configurations known to flush subnormal `f32` values, returning signed zero when appropriate. On PowerPC AltiVec, `flush_in` checks once whether QEMU has the documented input-flush bug and adapts expected behavior. Other targets call `x.flush()` directly.

## Dependencies
Depends on target cfgs for PowerPC, ARM NEON, AltiVec, VSX distinctions, `std::sync::OnceLock`, and architecture intrinsics for the QEMU probe.

## Integration Points
Used by elementwise helper functions and operation tests to accept scalar expectations that match hardware/backend subnormal behavior.

## Risks
Target-specific floating behavior is fragile and can change with hardware, QEMU, LLVM, or Rust backend updates. Incorrect flushing can hide real regressions or create spurious failures on affected targets.

## Test/Build Signals
Signals appear in float operation tests: passing on ARM/PowerPC targets indicates expected subnormal accommodations are aligned with observed behavior. Miri/native differences may require separate interpretation.
