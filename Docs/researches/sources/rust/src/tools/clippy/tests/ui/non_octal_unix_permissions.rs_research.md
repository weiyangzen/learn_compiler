# Research: sources/rust/src/tools/clippy/tests/ui/non_octal_unix_permissions.rs

## Purpose

This is a Clippy UI test for `non_octal_unix_permissions` (Unix permission literals written in non-octal form). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 4 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_octal_unix_permissions`. Functions and methods exercised: `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `mode`, `set_mode`, `unwrap`, `metadata`, `permissions`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 4 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::fs::{DirBuilder, File, OpenOptions, Permissions}`, `use std::os::unix::fs::{DirBuilderExt, OpenOptionsExt, PermissionsExt}`. Compiletest directives: `//@ignore-target: windows`. Crate-level attributes configure `warn(clippy::non_octal_unix_permissions)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_octal_unix_permissions` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `non_octal_unix_permissions`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 4 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@ignore-target: windows`. Annotation-like diagnostic comments counted: 4.
