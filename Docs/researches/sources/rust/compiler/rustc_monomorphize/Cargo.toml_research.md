# Research: sources/rust/compiler/rustc_monomorphize/Cargo.toml

## Purpose
This manifest defines the `rustc_monomorphize` compiler crate. The crate owns monomorphization collection, graph checks, mono-time checks, partitioning, and provider registration for the Rust compiler.

## Important APIs and Data Structures
The manifest sets package name `rustc_monomorphize`, version `0.0.0`, and edition `2024`. Its important exported behavior is not in the manifest itself, but the dependency list exposes the crate's required compiler layers: ABI/layout, data structures, diagnostics, HIR, indexed containers, middle IR/types, session configuration, spans, target data, and serialization/tracing.

## Control Flow
Cargo uses this file to compile the crate and resolve path dependencies to sibling compiler crates. The tidy comments indicate dependencies are alphabetically checked between `tidy-alphabetical-start` and `tidy-alphabetical-end`.

## Dependencies
Direct dependencies are `rustc_abi`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_index`, `rustc_macros`, `rustc_middle`, `rustc_session`, `rustc_span`, `rustc_target`, `serde`, `serde_json`, and `tracing`.

## Integration Points
This crate integrates with the rustc workspace through path dependencies. `rustc_middle` supplies `Providers` and mono item types, `rustc_hir` supplies root discovery input, `rustc_session` supplies options and target details, and `rustc_macros` enables diagnostic derives used by the crate's error definitions.

## Risks
Dependency changes can affect compiler layering. Adding a non-alphabetical dependency violates tidy expectations. Removing a dependency may fail builds in modules that rely on diagnostics, graph data structures, ABI checks, or serialization.

## Test and Build Signals
Primary signals are `cargo check`/bootstrap compilation of `rustc_monomorphize` and tidy checks for dependency order. Because this is a compiler-internal crate, integration failures normally appear as rustc build errors rather than standalone unit-test failures.
