# Research: sources/rust/library/compiler-builtins/libm/src/lib.rs

## Purpose

Defines the `libm` crate root. It establishes `no_std`, conditional unstable features, lint allowances, module structure, and public re-exports for the math API.

## Important APIs/Data Structures

The root enables `core_intrinsics`, `wasm_numeric_instr`, `f128`, and `f16` under cfgs emitted by the build script. It forbids `unsafe_op_in_unsafe_fn`, declares `mod libm_helper` and `mod math`, imports `core::{f32, f64}`, and publicly re-exports `libm_helper::*` and `math::*`.

## Control Flow

When the crate is compiled, cfg attributes select the feature set and lint behavior. Downstream users import symbols re-exported from `math` directly, or use the generic `Libm<T>` helper from `libm_helper.rs`.

## Dependencies

The file depends on cfgs from `build.rs`/`configure.rs` and sibling modules `libm_helper.rs` and `math`. It uses `core` instead of `std` because the crate is `no_std`.

## Integration Points

This is the public API gateway for all listed math implementations such as `acos`, `acosf`, `acosh`, and `acoshf`. It also integrates build configuration with source-level feature gates.

## Risks

Changing re-exports or cfg gates can break public API availability. Lint allowances are broad because fdlibm-derived math code uses many patterns Clippy would otherwise flag; tightening them may create noisy maintenance work.

## Test/Build Signals

Build signals include cfg-gated feature compilation, no-std compatibility, and public symbol availability. Tests in `libm-test` exercise the re-exported math functions through operation metadata.
