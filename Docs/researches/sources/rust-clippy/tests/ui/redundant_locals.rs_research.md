# Research: sources/rust-clippy/tests/ui/redundant_locals.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `no_effect`, `needless_pass_by_ref_mut`, `redundant_locals`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/redundant_locals.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 231 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn main`, `fn immutable`, `fn mutable`, `fn upgraded_mutability`, `fn downgraded_mutability`, `fn shadow_mutation`, `fn coercion`, `fn parameter`, `fn many`, `fn interleaved`, `fn block`, `fn closure`. Explicit implementation blocks detected: `impl Drop for WithDrop`. The test-relevant macro surface includes `rebind`, `external`, `with_span`, `rebind_outer_macro`, `dbg`, `vec`. Attributes and lint controls include `#![allow(unused, clippy::no_effect, clippy::needless_pass_by_ref_mut)]`, `#![warn(clippy::redundant_locals)]`, `#![feature(coroutines, stmt_expr_attributes)]`, `#[coroutine]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `immutable`, `mutable`, `upgraded_mutability`, `downgraded_mutability`, `shadow_mutation`, `coercion`, `parameter`, `many` and others isolate individual positive and negative cases. Named items `struct WithDrop`, `struct InnerDrop`, `struct ComposeDrop`, `struct WithoutDrop` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `rebind`, `external`, `with_span`, `rebind_outer_macro`, `dbg`, `vec` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use proc_macros::{external, with_span};`, `use std::sync::Mutex;`. External crate declarations: `proc_macros`. Compiletest auxiliary dependencies are declared with `//@aux-build:proc_macros.rs`. Referenced standard or core types include `Mutex`, `String`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
Compiletest directives present in the source: `//@aux-build:proc_macros.rs`. The active Clippy lint configuration mentions `clippy::no_effect`, `clippy::needless_pass_by_ref_mut`, `clippy::redundant_locals`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
