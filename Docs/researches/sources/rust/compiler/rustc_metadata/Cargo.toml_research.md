# Research: sources/rust/compiler/rustc_metadata/Cargo.toml

## Purpose

This manifest defines the `rustc_metadata` compiler crate. The crate owns metadata encoding/decoding integration, crate loading, dependency format decisions, native library collection, and related diagnostics.

## Important APIs/data structures

The package is named `rustc_metadata`, version `0.0.0`, edition `2024`. Dependencies include rustc-internal crates for ABI, AST, HIR, middle IR, sessions, targets, spans, serialization, diagnostics, and macros. External dependencies are `bitflags`, `libloading`, `odht`, `tempfile`, and `tracing`; AIX also depends on `libc`.

## Control flow

Cargo builds this crate as part of the compiler workspace. The dependency list determines which compiler subsystems `rustc_metadata` can reference while avoiding cycles through explicit path dependencies.

## Dependencies

Key dependencies are `rustc_middle`, `rustc_session`, `rustc_hir`, `rustc_ast`, `rustc_target`, `rustc_serialize`, `rustc_errors`, `rustc_macros`, and `rustc_proc_macro`. `libloading` supports proc-macro dylib loading. `tempfile` supports temporary metadata/interface workspaces.

## Integration points

`rustc_metadata` is consumed by driver and query infrastructure through exports in `src/lib.rs`. Its manifest must stay compatible with workspace linting and bootstrap dependency rules.

## Risks

Adding dependencies can introduce compiler crate cycles or bootstrap layering violations. Version bumps for external crates can affect host/target portability, especially `libloading`, `tempfile`, and AIX-only `libc`.

## Test/build signals

`cargo check -p rustc_metadata` is the direct manifest signal. Full bootstrap and target-specific builds validate conditional dependencies such as AIX `libc`.
