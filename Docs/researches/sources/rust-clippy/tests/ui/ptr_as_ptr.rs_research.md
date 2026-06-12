# Research: sources/rust-clippy/tests/ui/ptr_as_ptr.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `ptr_as_ptr`, `msrv`, `unnecessary_cast`, `transmute_null_to_fn`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/ptr_as_ptr.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 237 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `mod issue_11278_a`, `struct T`, `mod issue_11278_b`, `fn f`, `fn main`, `fn _msrv_1_37`, `fn _msrv_1_38`, `mod null`, `fn use_path_mut`, `fn full_path_mut`, `fn core_path_mut`, `fn full_core_path_mut`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `inline`, `external`, `with_span`, `addr_of_mut`. Attributes and lint controls include `#![warn(clippy::ptr_as_ptr)]`, `#[derive(Debug)]`, `#[inline_macros]`, `#[clippy::msrv = "1.37"]`, `#[clippy::msrv = "1.38"]`, `#[allow(clippy::unnecessary_cast)]`, `#[allow(clippy::transmute_null_to_fn)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `f`, `_msrv_1_37`, `_msrv_1_38`, `use_path_mut`, `full_path_mut`, `core_path_mut`, `full_core_path_mut`, `use_path` and others isolate individual positive and negative cases. Named items `mod issue_11278_a`, `struct T`, `mod issue_11278_b`, `mod null`, `mod null_ptr_infer`, `mod null_entire_infer` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `inline`, `external`, `with_span`, `addr_of_mut` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use proc_macros::{external, inline_macros, with_span};`, `use std::ptr;`, `use core::ptr;`. External crate declarations: `proc_macros`. Compiletest auxiliary dependencies are declared with `//@aux-build:proc_macros.rs`. Referenced standard or core types include `String`, `Box`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Pointer examples intentionally sit near unsafe or raw-pointer APIs; type inference and constness preservation are key to avoiding false positives.

## Test/build signals
Compiletest directives present in the source: `//@aux-build:proc_macros.rs`. The active Clippy lint configuration mentions `clippy::ptr_as_ptr`, `clippy::msrv`, `clippy::unnecessary_cast`, `clippy::transmute_null_to_fn`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
