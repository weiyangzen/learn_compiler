# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/mod.rs

## Purpose

`mod.rs` is the x86_64 architecture-module facade for `core_arch`, declaring sibling intrinsic modules and re-exporting their public APIs with stability attributes.

## Important APIs/Data Structures

The file imports `macros` with `#[macro_use]`, declares modules including `fxsr`, `sse`, `sse2`, `sse41`, `sse42`, `xsave`, `bmi`, `bmi2`, `tbm`, `bswap`, `rdrand`, `cmpxchg16b`, `bt`, `avx512fp16`, `amx`, and `movrs`, then `pub use`s each module.

## Control Flow

There is no runtime control flow. Compilation builds the module tree, applies stable or unstable feature metadata to each re-export, and exposes the selected symbols to `crate::core_arch::arch::x86_64` consumers.

## Dependencies

Dependencies are all sibling x86_64 modules and Rust stability attributes such as `simd_x86`, `stdarch_x86_avx512`, `cmpxchg16b_intrinsic`, and `movrs_target_feature`.

## Integration Points

This file is the integration point between individual instruction-family files and the public architecture namespace used by tests and downstream callers.

## Risks

Risks include accidentally changing public API visibility, applying the wrong stability feature to a module, or forgetting to re-export a new sibling module.

## Test/Build Signals

Build signals are whole-crate compilation and public import tests. Any missing module, wrong stability gate, or duplicate symbol usually fails during `core_arch` or stdarch test builds.
