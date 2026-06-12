# Research: sources/rust/library/portable-simd/crates/core_simd/src/lib.rs

## Purpose
This is the crate root for `core_simd`. It enables required unstable features, configures crate-level lints and documentation behavior, and re-exports the public SIMD module.

## Important APIs/Data Structures
The crate is `#![no_std]` and enables features including `portable_simd` prerequisites such as `repr_simd`, `core_intrinsics`, `f16`, staged API support, and architecture-specific stdarch features under `cfg_attr`. It declares `#[path = "mod.rs"] mod core_simd;` and `pub use self::core_simd::simd;`.

## Control Flow
At compile time, conditional feature gates are selected based on target architecture and target features. Runtime behavior is delegated to modules under `mod.rs`.

## Dependencies
It depends on nightly Rust internal and unstable features, rustdoc configuration, Clippy/rustc lints, and architecture-specific stdarch feature gates.

## Integration Points
The file is the standalone crate entry point for the portable-simd workspace while sharing module content with code intended for standard library integration. The `simd` module is the public API surface consumed by examples and users.

## Risks
Feature gates are nightly-sensitive and may break as compiler internals evolve. Lint levels are strict: missing docs, unreachable public items, unsafe-operation discipline, and undocumented unsafe blocks can fail builds.

## Test/Build Signals
Successful `cargo check`, `cargo test`, `cargo clippy`, and `cargo doc` on nightly and CI target matrices validate crate-root configuration.
