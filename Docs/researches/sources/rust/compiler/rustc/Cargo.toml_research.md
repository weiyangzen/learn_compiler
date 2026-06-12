# Research: sources/rust/compiler/rustc/Cargo.toml

## Purpose
This manifest defines the `rustc-main` package, the binary crate that builds the `rustc` executable wrapper. Its purpose is to connect the top-level executable to `rustc_driver` while ensuring selected compiler crates are present in the sysroot for external codegen backends and stable MIR consumers.

## Important APIs/Data Structures
The important structures are Cargo package metadata, path dependencies, target-specific dependency overrides, optional `tikv-jemalloc-sys`, and feature definitions. Features forward to `rustc_driver_impl` for `check_only`, `llvm`, `llvm_enzyme`, `llvm_offload`, `max_level_info`, and `rustc_randomized_layouts`.

## Control Flow
Cargo resolves `rustc-main` with local path dependencies on `rustc_driver`, `rustc_driver_impl`, `rustc_codegen_ssa`, `rustc_public`, and `rustc_public_bridge`. Enabling features changes the compiled driver implementation or allocator linkage. On WASI, exact versions of `getrandom` and `wasi` are pinned to avoid pulling in a package with a binary blob.

## Dependencies
Internal dependencies are compiler crates in sibling directories. The optional allocator dependency is `tikv-jemalloc-sys` with `override_allocator_on_supported_platforms`. The build dependency is `rustc_windows_rc`, used by the crate build script for Windows resources.

## Integration Points
The manifest integrates with bootstrap and Cargo feature selection for compiler builds. It also explicitly keeps `rustc_codegen_ssa` and `rustc_public_bridge` in the sysroot for consumers outside the in-tree compiler build.

## Risks
Feature forwarding must stay synchronized with `rustc_driver_impl`; otherwise bootstrap feature sets may silently omit intended behavior. The WASI pins are intentionally exact, so dependency updates require care. Removing apparently unused path dependencies can break sysroot contents even if the binary source does not call into them directly.

## Test/Build Signals
Cargo manifest validation, bootstrap compiler builds, and feature-specific builds are the main signals. The tidy alphabetical comments indicate dependency ordering is checked by repository tooling.
