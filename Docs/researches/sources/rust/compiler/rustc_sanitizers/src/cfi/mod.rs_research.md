# Research: sources/rust/compiler/rustc_sanitizers/src/cfi/mod.rs

## Purpose

`cfi/mod.rs` is the public module entry for LLVM Control Flow Integrity support in `rustc_sanitizers`. It documents the CFI area, exposes the `typeid` submodule, and reexports the primary type-id API.

## Important APIs and Data Structures

- `pub mod typeid` contains CFI type metadata identifier generation.
- Reexports expose `TypeIdOptions`, `typeid_for_fnabi`, and `typeid_for_instance` from `crate::cfi::typeid`.

## Control Flow

There is no executable control flow in this file. It acts as a facade so callers can use `rustc_sanitizers::cfi::typeid_for_fnabi` or `rustc_sanitizers::cfi::typeid_for_instance` without importing the nested module directly.

## Dependencies

The file depends only on the local `cfi::typeid` module. Its documentation points readers to the LLVM CFI and cross-language CFI design context in Rust tracking issue material.

## Integration Points

Compiler code that needs LLVM CFI metadata should import through this module. The reexports preserve a stable local API while the concrete implementation remains in `src/cfi/typeid` and its Itanium C++ ABI backend.

## Risks

The main risk is API drift: removing or renaming the reexports would force all CFI callers to use deeper paths. Documentation should remain aligned with the actual implementation and tracking issue status.

## Test and Build Signals

Build signals are successful imports of the reexported items from downstream compiler code. Functional tests are indirect and come from CFI type-id generation and codegen tests.
