# Research: sources/rust/compiler/rustc_interface/Cargo.toml

## Purpose
This manifest defines the `rustc_interface` compiler crate, its edition, dependencies, dev-dependencies, and optional feature flags. It is the build contract for the crate that exposes the high-level compiler driver interface.

## Important APIs/Data Structures
The package is named `rustc_interface`, version `0.0.0`, edition `2024`. Dependencies list the compiler crates needed for parsing, lowering, analysis, codegen integration, diagnostics, session management, query implementation, and utilities. Features include `check_only`, `llvm`, `llvm_enzyme`, and `llvm_offload`.

## Control Flow
Cargo uses this manifest to resolve crate dependencies and optional feature activation. Enabling `llvm` pulls in optional `rustc_codegen_llvm`; `check_only` forwards to the optional LLVM backend feature when present; LLVM Enzyme and offload features forward feature flags to dependent compiler crates.

## Dependencies
The manifest depends almost entirely on sibling compiler crates under `../rustc_*`, plus external `rand` and `tracing`. The dev-dependency section adds `rustc_abi`.

## Integration Points
This crate sits near the top of the compiler dependency graph and links together parser, session, lint, query, trait selection, MIR, metadata, and codegen crates. Driver crates and tests consume the public APIs exposed by `rustc_interface`.

## Risks
Feature wiring must match optional dependency names and downstream backend feature names. Adding dependencies here can affect compiler build order and cycles. Tidy alphabetical comments indicate dependency ordering is checked by project tooling.

## Test/Build Signals
Signals include Cargo metadata resolution, compiler bootstrap, feature-specific builds with `llvm`, `llvm_enzyme`, `llvm_offload`, and tidy checks for dependency ordering.
