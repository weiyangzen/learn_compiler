# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/mod.rs

## Purpose

This file is the module entry point for LoongArch64 LSX intrinsics. It wires together type definitions, generated LLVM-backed wrappers, portable Rust SIMD implementations, and tests under one public module surface.

## Important APIs and Data Structures

- `mod types;` contains LSX public register types and internal vector ABI helper types.
- `pub use self::types::*;` exports LSX types under the unstable `stdarch_loongarch` feature.
- `mod generated;` contains generated wrappers for target-specific LLVM LSX intrinsics.
- `pub use self::generated::*;` exports generated public intrinsic functions.
- `mod portable;` contains macro-based Rust SIMD implementations for LSX intrinsics that can be expressed via generic SIMD operations.
- `pub use self::portable::*;` exports those portable intrinsic functions.
- `#[cfg(test)] mod tests;` includes LSX tests only in test builds.

## Control Flow

There is no runtime control flow. The module performs compile-time declaration and re-export ordering. Types are declared before generated and portable intrinsics, so both implementation modules can refer to the shared type definitions through the module hierarchy.

## Dependencies

- Depends on sibling files `types.rs`, `generated.rs`, `portable.rs`, and conditionally `tests.rs`.
- Uses the unstable `stdarch_loongarch` feature gate on all public re-exports.
- Uses `#[rustfmt::skip]` around module declarations and re-exports, reflecting the wider `stdarch` convention for generated or layout-sensitive intrinsic modules.

## Integration Points

- This is the file imported by the parent LoongArch64 architecture module to expose LSX APIs to users.
- It is the integration boundary between handwritten/module organization code and generated/portable intrinsic implementations.
- Public API consumers do not import `generated` or `portable` directly; they receive a flattened LSX namespace through this module.

## Risks

- Re-export ordering can affect name resolution if a symbol exists in both `generated.rs` and `portable.rs`; duplicate public symbols would fail compilation or force a design decision.
- Removing the feature gate from a re-export would accidentally expose unstable architecture APIs.
- Omitting a module or re-export would make otherwise valid intrinsic definitions unreachable from the architecture namespace.
- Test coverage is conditional, so non-test builds only validate module wiring through normal compilation.

## Test and Build Signals

- A standard `core_arch` build for LoongArch64 should catch missing modules, duplicate names, or broken re-exports.
- Test builds should ensure `tests.rs` still resolves through this module after changes to generated or portable symbols.
- API surface checks should confirm LSX types and intrinsics remain reachable from the expected `core::arch::loongarch64` path under `stdarch_loongarch`.
