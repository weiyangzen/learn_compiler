# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-bmi.rs
## Purpose
This run-pass test validates Miri shims for BMI1 and BMI2 scalar x86 intrinsics. It compiles with `-C target-feature=+bmi1,+bmi2`, verifies that both independent features are detected, and tests 32-bit plus `x86_64`-only 64-bit variants of bit extraction, parallel bit extract/deposit, and zero-high-bits operations.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Top-level helpers are `test_bmi_32()` and `test_bmi_64()`.
- Tested 32-bit intrinsics include `_bextr_u32`, `_bextr2_u32`, `_pext_u32`, `_pdep_u32`, and `_bzhi_u32`.
- Tested 64-bit intrinsics include `_bextr_u64`, `_bextr2_u64`, `_pext_u64`, `_pdep_u64`, and `_bzhi_u64`, gated behind `#[cfg(target_arch = "x86_64")]`.
- The non-`x86_64` `test_bmi_64()` is an empty stub to keep `main()` uniform across targets.

## Control Flow
`main()` asserts both `is_x86_feature_detected!("bmi1")` and `is_x86_feature_detected!("bmi2")`, then calls the 32-bit and 64-bit test groups. `test_bmi_32()` runs nested checks for extraction ranges, zero-length extractions, random control values, `pext`/`pdep` masks, identity masks, and `_bzhi_u32` counts from 0 through 512. On `x86_64`, `test_bmi_64()` mirrors those cases for 64-bit operands and verifies behavior beyond the 64-bit element width.

## Dependencies
- Requires `//@only-target: x86_64 i686` and `//@compile-flags: -C target-feature=+bmi1,+bmi2`.
- Depends only on `std::arch` scalar BMI intrinsics and standard integer operations.
- Uses compile-time `cfg` to avoid 64-bit intrinsic calls on 32-bit x86.
- No external fixtures, helper modules, or project-wide state are used.

## Integration Points
This file integrates with Miri's x86 shim tests as the scalar bit-manipulation counterpart to SIMD intrinsic tests. It directly checks the runtime feature detector and the intrinsic shims for BMI1 and BMI2, including the fact that the two feature flags are independent even though the test enables both together.

## Risks
- `_bextr*` and `_bzhi*` depend on x86-specific count masking and out-of-range behavior; using Rust shift semantics directly would be wrong for high counts.
- `_pext*` and `_pdep*` are easy to invert or implement with incorrect bit ordering.
- 32-bit and 64-bit variants have similar names but different width and availability constraints; accidental unconditional 64-bit use would break `i686`.
- Random-looking constants are regression vectors for upper control bits, so simplifying them could reduce coverage.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686` with BMI1 and BMI2 target features.
- Expected runtime signal: both feature-detection assertions pass and all scalar `assert_eq!` checks pass.
- Failures point to BMI feature detection, bit-ordering errors, count masking, width-specific behavior, or incorrect `cfg` handling for 64-bit intrinsics.
