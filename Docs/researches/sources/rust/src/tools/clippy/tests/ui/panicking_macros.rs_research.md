# Research: sources/rust/src/tools/clippy/tests/ui/panicking_macros.rs

## Purpose

This is a Clippy UI test for `unimplemented` (`unimplemented` lint behavior); `unreachable` (`unreachable` lint behavior); `todo` (`todo` lint behavior); `panic` (`panic` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 19 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `unimplemented`, `unreachable`, `todo`, `panic`. Functions and methods exercised: `inline_const`, `panic`, `panic_const`, `todo`, `unimplemented`, `unreachable`, `core_versions`, `assert`, `assert_msg`, `debug_assert`, `debug_assert_msg`, `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `panic`, `todo`, `unimplemented`, `unreachable`, `assert`, `assert_eq`, `assert_ne`, `debug_assert`, `debug_assert_eq`, `debug_assert_ne`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, and the test relies on compiletest comparing 19 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `extern crate core`, `use core::{panic, todo, unimplemented, unreachable}`. Compiletest directives: none. Crate-level attributes configure `allow(clippy::assertions_on_constants, clippy::eq_op, clippy::let_unit_value)`, `warn(clippy::unimplemented, clippy::unreachable, clippy::todo, clippy::panic)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `unimplemented`, `unreachable`, `todo`, `panic` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `unimplemented`, `unreachable`, `todo`, `panic`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 19 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 19.
