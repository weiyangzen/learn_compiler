# Research: sources/rust/compiler/rustc_index_macros/Cargo.toml

## Purpose

This manifest defines the `rustc_index_macros` proc-macro crate, which supplies the `newtype_index!` macro re-exported by `rustc_index`.

## Important APIs/Data Structures

The manifest configures the crate as `proc-macro = true`. It enables parsing and code generation through `syn`, `quote`, and `proc-macro2`. The only declared feature is `nightly`.

## Control Flow

Cargo builds this crate as a procedural macro library using edition 2024. The `nightly` feature is forwarded from `rustc_index` when default features are enabled.

## Dependencies

Dependencies are `proc-macro2`, `quote`, and `syn` with `full` and `extra-traits` features. There are no rustc-internal crate dependencies in the manifest.

## Integration Points

`rustc_index` depends on this crate and re-exports `newtype_index!`, making this proc macro available to compiler crates for typed index declarations.

## Risks

Upgrades to `syn` or token-generation crates can affect parsing compatibility. Feature mismatches with `rustc_index` can alter generated nightly-only attributes or implementations.

## Test/Build Signals

Build signals include successful proc-macro compilation and downstream macro expansion in `rustc_index/src/vec/tests.rs` and compiler crates that define typed index newtypes.
