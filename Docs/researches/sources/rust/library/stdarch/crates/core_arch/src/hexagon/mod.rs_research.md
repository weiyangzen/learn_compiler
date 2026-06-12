# Research: sources/rust/library/stdarch/crates/core_arch/src/hexagon/mod.rs

## Purpose

`hexagon/mod.rs` is the top-level module for Qualcomm Hexagon architecture intrinsics in `core_arch`. It documents the architecture coverage and exposes submodules for scalar DSP intrinsics and the two Hexagon Vector Extensions vector-length modes.

## Important APIs and Data Structures

- `pub mod scalar` exposes scalar Hexagon DSP intrinsics for arithmetic, multiply, shift, saturate, compare, and floating-point operations.
- `pub mod v64` exposes HVX intrinsics for 64-byte, 512-bit vector mode.
- `pub mod v128` exposes HVX intrinsics for 128-byte, 1024-bit vector mode.
- All three modules are marked `#[unstable(feature = "stdarch_hexagon", issue = "151523")]`.

## Control Flow

This file has no runtime control flow. Its compile-time role is module declaration and documentation. Both HVX modules are declared unconditionally, while actual intrinsic usability is controlled by target features selected when compiling for Hexagon.

## Dependencies

The module depends on sibling module files `scalar`, `v64`, and `v128` existing in the Hexagon architecture directory. It also depends on Rust's unstable feature gating for `stdarch_hexagon` and on target-feature flags for HVX vector length mode selection.

## Integration Points

This is the public entry point for Hexagon intrinsics under `core_arch`. Users select scalar operations through `scalar`, 64-byte HVX operations through `v64`, and 128-byte HVX operations through `v128`. The documentation states the expected compiler flags: `-C target-feature=+hvx-length64b` for 64-byte mode and `-C target-feature=+hvx-length128b` for 128-byte mode.

## Risks

Because both HVX vector modules are available unconditionally at the module level, users may see APIs that still require the correct target features to compile or execute safely. The documented default vector length differs by HVX version: v66 and later default to 128-byte mode, while v60 through v65 default to 64-byte mode. Any mismatch between documentation, target-feature requirements, and submodule gating can create confusing compile errors.

## Test and Build Signals

Build signals include successful module resolution for `scalar`, `v64`, and `v128`, preservation of the `stdarch_hexagon` unstable gate, and correct target-feature diagnostics for HVX APIs. Useful validation should compile Hexagon scalar code and separate HVX examples with `+hvx-length64b` and `+hvx-length128b` target features.
