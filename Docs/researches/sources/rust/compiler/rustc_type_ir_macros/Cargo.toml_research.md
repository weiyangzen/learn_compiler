# Research: sources/rust/compiler/rustc_type_ir_macros/Cargo.toml

## Purpose

This manifest defines the `rustc_type_ir_macros` procedural macro crate used by `rustc_type_ir` to derive traversal, folding, lifting, and generic visitation implementations for type-ir structures.

## Important APIs and Data Structures

- Package metadata: name `rustc_type_ir_macros`, version `0.0.0`, edition `2024`.
- `[lib] proc-macro = true` declares a proc-macro crate.
- Feature `nightly = []` gates behavior that differs when rustc's internal nightly macro support is available.
- Dependencies are `proc-macro2`, `quote`, `syn` with `full` and `visit-mut`, and `synstructure`.

## Control Flow

Cargo builds this crate as a procedural macro library before crates that derive its macros. Enabling the `nightly` feature changes the exported `GenericTypeVisitable` macro behavior in `src/lib.rs`, while the manifest itself only declares the feature flag.

## Dependencies

The crate depends on parser/token-generation libraries rather than rustc internal crates: `syn` parses item structures, `quote` emits tokens, `proc-macro2` represents token streams, and `synstructure` simplifies derive generation. The source code emits paths into `rustc_type_ir`, so consumer crates must provide those APIs.

## Integration Points

`rustc_type_ir` imports derives such as `TypeVisitable_Generic`, `TypeFoldable_Generic`, `Lift_Generic`, and `GenericTypeVisitable`. The manifest's tidy comments indicate dependency ordering is checked by Rust's tidy tooling. Edition 2024 must match compiler bootstrap support.

## Risks

Dependency version changes can alter generated token behavior or parsing compatibility. Removing `proc-macro = true` would make all derives unavailable. Feature mismatch with `rustc_type_ir`'s `nightly` configuration can produce duplicate or missing macro behavior.

## Test and Build Signals

Signals include `cargo check`/bootstrap compiling the proc-macro crate, expansion of all derives in `rustc_type_ir`, tidy passing alphabetical dependency checks, and builds in both `nightly` and non-nightly feature modes.
