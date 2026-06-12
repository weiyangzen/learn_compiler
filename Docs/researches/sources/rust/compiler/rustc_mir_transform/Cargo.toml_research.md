# Research: sources/rust/compiler/rustc_mir_transform/Cargo.toml

## Purpose

`Cargo.toml` declares the `rustc_mir_transform` compiler crate package metadata and dependencies.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_mir_transform"`, `version = "0.0.0"`, `edition = "2024"`.
- Dependencies include external crates `either`, `itertools`, `smallvec`, and `tracing`.
- Internal path dependencies include core rustc crates such as `rustc_middle`, `rustc_mir_dataflow`, `rustc_const_eval`, `rustc_hir`, `rustc_index`, `rustc_span`, and trait/target/session support crates.

## Control Flow

This manifest has no runtime control flow. Cargo/rustbuild reads it to construct the crate dependency graph for MIR transform compilation.

## Dependencies

The key dependency for this work item is `rustc_mir_dataflow = { path = "../rustc_mir_dataflow" }`, which lets MIR transforms consume the dataflow framework and analyses. The dependency list is guarded by tidy alphabetical comments.

## Integration Points

`rustc_mir_transform` sits downstream of `rustc_mir_dataflow` and uses MIR dataflow analyses in optimization, validation, and transformation passes. The manifest integrates that crate into the compiler workspace build.

## Risks

Removing or mispointing internal path dependencies breaks compiler crate builds. Tidy may enforce alphabetical ordering between the tidy comments. External version changes can affect reproducibility of compiler builds.

## Test and Build Signals

The primary signal is a successful compiler build including `rustc_mir_transform`. Tidy checks should pass for dependency ordering, and downstream MIR transform tests should compile against `rustc_mir_dataflow`.
