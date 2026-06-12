# Research: sources/rust/compiler/rustc_lint_defs/Cargo.toml

## Purpose

This manifest defines the internal `rustc_lint_defs` crate. The crate supplies lint-definition data structures and derives used by the compiler lint system.

## Important APIs and Data Structures

- Package name: `rustc_lint_defs`.
- Version: `0.0.0`.
- Edition: `2024`.
- Dependencies are workspace path crates plus `serde` with `derive`.

## Control Flow

As a Cargo manifest, this file has no runtime control flow. Its build-time role is to declare crate metadata and dependency edges for Cargo/rustbuild.

## Dependencies

The crate depends on:

- `rustc_data_structures`
- `rustc_error_messages`
- `rustc_hir_id`
- `rustc_macros`
- `rustc_serialize`
- `rustc_span`
- `serde` version `1.0.125` with the `derive` feature

The dependency block is guarded by tidy alphabetical comments, so dependency ordering is part of repository style enforcement.

## Integration Points

`rustc_lint_defs` is an internal compiler crate consumed by lint infrastructure crates such as `rustc_lint`. The path dependencies tie it to sibling compiler crates under `sources/rust/compiler`. `rustc_macros` likely provides derives used by lint definition types, while `serde` and `rustc_serialize` support serialization paths.

## Risks

Changing the edition or dependencies can affect many downstream compiler crates. The tidy alphabetical markers mean adding dependencies out of order can fail style checks. The explicit `serde` version and feature set should remain compatible with the wider compiler workspace dependency policy.

## Test/Build Signals

Relevant signals are Cargo/rustbuild metadata resolution, tidy checks for alphabetical dependency ordering, and successful compilation of crates that depend on `rustc_lint_defs`. Since this file has no code, failures would appear as manifest, dependency resolution, or workspace policy errors.
