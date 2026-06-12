# Research: sources/rust/src/tools/clippy/clippy_dev/src/new_lint.rs

## Purpose

`new_lint.rs` implements `cargo dev new_lint`, which scaffolds a new Clippy lint implementation and matching tests. It supports early/late passes, cargo-category project tests, typed lint directories, and optional MSRV boilerplate.

## Important APIs and Data Structures

Public items are `Pass` and `create`. Internal helpers include `LintData`, `Context`, `create_lint`, `create_test`, `add_lint`, `write_file`, `to_camel_case`, template generators, `create_lint_for_ty`, `setup_mod_file`, and `parse_mod_file`.

## Control Flow

`create` normalizes cargo lints into the `cargo` type, builds `LintData`, writes a lint source file or typed submodule file, creates UI or UI-cargo test scaffolding, updates `clippy_lints/src/lib.rs` for top-level lints, and prints guidance. Typed lint creation updates the target `mod.rs` with a declaration, pass macro entry, and module declaration.

## Dependencies

The module depends on `clap::ValueEnum`, `indoc`, filesystem and open-options APIs, parser cursor utilities for scanning `mod.rs`, and `Version` for `#[clippy::version]`.

## Integration Points

`main.rs` dispatches `NewLint` here and then regenerates lint declarations. CI verifies it by creating one early and one late lint, running `cargo check`, and resetting the repository.

## Risks

The scaffolder assumes stable marker comments and pass macro shapes in `clippy_lints`. It uses create-new semantics to avoid overwriting files. The file contains duplicated text at the start of the MSRV match expression in the provided source, which would be a compile risk if present in active code.

## Test and Build Signals

Signals include successful `cargo dev new_lint --name ... --pass early/late`, generated source and test files, clean `cargo check`, updated generated declarations, and passing `test_camel_case`.
