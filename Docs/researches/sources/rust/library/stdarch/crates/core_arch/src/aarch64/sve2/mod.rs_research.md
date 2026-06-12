# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/mod.rs

## Purpose

This module is the public entry point for AArch64 SVE2 intrinsics inside `core_arch`. It wires the generated SVE2 bindings into the architecture module, imports shared SVE and compiler intrinsic support, and attaches the generated SVE2 load/store tests in test builds.

## Important APIs/Data Structures

- `pub use self::generated::*` re-exports the generated SVE2 intrinsic API.
- `mod generated;` points to the generated implementation body.
- `use super::sve::*;` makes SVE types and helpers available to generated SVE2 code through `super::*`.
- `use crate::intrinsics::*;` gives generated wrappers access to low-level Rust compiler intrinsics.
- `mod ld_st_tests;` includes the AArch64 SVE2 load/store test file only under `#[cfg(test)]`.

## Control Flow

There is no runtime control flow. Compile-time module loading is the main behavior: import SVE symbols, import compiler intrinsics, include the generated module without rustfmt changes, re-export generated APIs under the unstable `stdarch_aarch64_sve` feature, and include tests when building the test configuration.

## Dependencies

The module depends on the sibling `super::sve` module, `crate::intrinsics`, `generated.rs`, and `ld_st_tests_aarch64.rs`. Its stability and API contents are controlled by Rust attributes rather than local function bodies.

## Integration Points

The parent AArch64 architecture module exposes this module when the appropriate target and feature gates are available. Generated SVE2 code relies on the imports in this file, so changes here can affect every SVE2 wrapper. Test integration is local: `ld_st_tests_aarch64.rs` is wired with an explicit `#[path]` attribute to keep the generated test file beside the module.

## Risks

- Removing `use super::sve::*` can break generated code that expects inherited SVE vector types and predicates.
- The entire public SVE2 surface is generated; manual edits to `generated.rs` or mismatched generator output can cause broad API drift.
- The unstable feature annotation is shared across generated exports, so stabilization or gating changes need careful coordination with the parent architecture module.

## Test/Build Signals

Build success confirms `generated.rs` compiles with the imported SVE and intrinsic symbols. Test builds additionally compile and run `ld_st_tests_aarch64.rs` on SVE/SVE2-capable configurations.
