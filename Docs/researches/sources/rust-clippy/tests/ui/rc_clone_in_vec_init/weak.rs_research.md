# Research: sources/rust-clippy/tests/ui/rc_clone_in_vec_init/weak.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `rc_clone_in_vec_init`, `useless_vec`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/rc_clone_in_vec_init/weak.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 100 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn main`, `fn should_warn_simple_case`, `fn should_warn_simple_case_with_big_indentation`, `fn should_warn_complex_case`, `fn should_not_warn_custom_weak`, `struct Weak`, `fn new`, `fn should_not_warn_vec_from_elem_but_not_weak`, `fn should_not_warn_vec_macro_but_not_from_elem`. Explicit implementation blocks detected: `impl Weak`. The test-relevant macro surface includes `vec`, `dbg`. Attributes and lint controls include `#![warn(clippy::rc_clone_in_vec_init)]`, `#![allow(clippy::useless_vec)]`, `#[derive(Clone)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `should_warn_simple_case`, `should_warn_simple_case_with_big_indentation`, `should_warn_complex_case`, `should_not_warn_custom_weak`, `new`, `should_not_warn_vec_from_elem_but_not_weak`, `should_not_warn_vec_macro_but_not_from_elem` isolate individual positive and negative cases. Named items `struct Weak` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `vec`, `dbg` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::rc::{Rc, Weak as UnSyncWeak};`, `use std::sync::{Arc, Mutex, Weak as SyncWeak};`. Referenced standard or core types include `Rc`, `Arc`, `Weak`, `Mutex`, `String`, `Box`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
Compiletest directives present in the source: `//@no-rustfix: overlapping suggestions`. The active Clippy lint configuration mentions `clippy::rc_clone_in_vec_init`, `clippy::useless_vec`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
