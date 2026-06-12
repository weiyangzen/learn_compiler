# Research: sources/rust/compiler/rustc_macros/Cargo.toml

## Purpose

This manifest defines `rustc_macros`, the compiler-internal procedural macro crate that provides derives and attribute macros used throughout rustc.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_macros"`, `version = "0.0.0"`, `edition = "2024"`.
- Library setting `proc-macro = true`.
- Dependencies: `fluent-bundle`, `fluent-syntax`, `proc-macro2`, `quote`, `syn` with `full`, and `synstructure`.

## Control Flow

Cargo compiles this crate as a procedural macro dynamic library. The `build.rs` gate runs before compilation and enforces that the compiler is built through bootstrap or with `RUSTC_BOOTSTRAP`.

## Dependencies

`syn` and `synstructure` parse and traverse input ASTs, `quote` and `proc-macro2` emit generated Rust tokens, and Fluent crates validate diagnostic messages used by the diagnostics macros.

## Integration Points

Rustc crates import derives such as `Diagnostic`, `Subdiagnostic`, `Lift`, serialization derives, query macros, and compiler-specific helper macros from this crate. Dependency versions affect generated code behavior across the compiler workspace.

## Risks

Because this is a proc-macro crate, dependency upgrades can change parsing spans, token emission, or error formatting across many compiler crates. Removing `syn/full` would break macros that parse complete impl blocks or rich item syntax.

## Test and Build Signals

Signals include building rustc through bootstrap, compiling crates that derive every macro exported from `src/lib.rs`, and UI tests that assert diagnostic macro validation errors and generated-code behavior.
