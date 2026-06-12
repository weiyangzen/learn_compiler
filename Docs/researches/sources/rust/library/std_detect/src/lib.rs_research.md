# Research: sources/rust/library/std_detect/src/lib.rs

## Purpose
This file is the crate root for `std_detect`, the internal no-std runtime CPU feature detection library used by Rust's standard library and stdarch feature-detection macros.

## Important APIs/Data Structures
- Public module: `pub mod detect`, marked `#[doc(hidden)]` and unstable under `stdarch_internal`.
- Crate attributes enable staged API/doc cfg/internal unstable support, deny Rust 2018 idiom issues, and opt into `#![no_std]`.
- Conditional `extern crate std` is imported only for tests.
- `extern crate alloc` remains for compatibility with a noted rust-lang issue.

## Control Flow
There is no runtime control flow in this root file. Compilation configures feature gates and exposes the `detect` module. Tests get access to `std` and macro imports; normal builds remain `no_std`.

## Dependencies
The crate depends on `core` implicitly, `alloc` explicitly, and `std` only under `cfg(test)`. Its public surface delegates to the internal `detect` module, which contains target-specific runtime detection implementations.

## Integration Points
The documentation lists the target-specific macros that users call indirectly: `is_x86_feature_detected!`, `is_arm_feature_detected!`, `is_aarch64_feature_detected!`, `is_riscv_feature_detected!`, `is_mips_feature_detected!`, `is_powerpc_feature_detected!`, `is_loongarch_feature_detected!`, and `is_s390x_feature_detected!`. The test files in this work item import `std_detect` and use those macros through the crate root configuration.

## Risks
Because this is an unstable internal crate root, feature-gate or crate-attribute changes can affect all target detection code. Removing the explicit `alloc` import may re-trigger the referenced compatibility issue. Accidentally losing `no_std` would change integration assumptions for standard-library builds.

## Test/Build Signals
Any `std_detect` test compile exercises this root. The listed tests require `stdarch_internal` and architecture-specific feature gates, so failures here would appear broadly as macro import, unstable feature, or module visibility errors.
