# Research: sources/rust/compiler/rustc_codegen_llvm/Cargo.toml

## Purpose

`Cargo.toml` declares the `rustc_codegen_llvm` crate, the production LLVM backend used as a comparison point for selected GCC backend research files.

## Important APIs/Data Structures

Important metadata includes package name/version/edition, `[lib] test = false`, dependencies on rustc private crates and external crates such as `bitflags`, `gimli`, `libc`, `libloading`, `object`, `smallvec`, and `tracing`, plus feature flags `check_only`, `llvm_enzyme`, and `llvm_offload`.

## Control Flow

Cargo uses this manifest to build the LLVM backend crate inside the compiler workspace. The dependency list defines the crate graph, and feature selection controls optional LLVM check-only, Enzyme, and offload functionality.

## Dependencies

Dependencies are rustc workspace crates under `../`, the external crates named in the manifest, and the `rustc_llvm` binding crate.

## Integration Points

The file integrates the LLVM backend into the Rust compiler workspace. For this work item, it provides context for LLVM ABI and allocator files that can be compared with GCC backend equivalents.

## Risks

Risks include dependency version drift, feature flags not matching code `cfg`s, and private rustc crate API changes requiring coordinated manifest updates.

## Test/Build Signals

Signals are successful Cargo metadata resolution and compiler workspace builds with default and selected feature combinations.
