# Research: sources/rust-clippy/tests/ui/non_octal_unix_permissions.rs

## Purpose

`sources/rust-clippy/tests/ui/non_octal_unix_permissions.rs` is a Rust Clippy UI test for Unix permission literals written in non-octal form. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_octal_unix_permissions` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: Unix permission literals written in non-octal form; focus area: mode constants passed to Unix permission APIs.
- Lint configuration references: `clippy::non_octal_unix_permissions`.
- Local declarations: fn items: main.
- Compiletest directives: `ignore-target: windows`.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non octal unix permissions cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::fs::{DirBuilder, File, OpenOptions, Permissions}, use std::os::unix::fs::{DirBuilderExt, OpenOptionsExt, PermissionsExt}.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 42-line UI fixture under Clippy emits the expected `non_octal_unix_permissions`-related diagnostics at 4 inline marker(s).
