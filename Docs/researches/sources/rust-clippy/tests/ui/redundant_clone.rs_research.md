# Research: sources/rust-clippy/tests/ui/redundant_clone.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `redundant_clone`, `drop_non_drop`, `implicit_clone`, `pathbuf_init_then_push` and related cases. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/redundant_clone.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 293 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn main`, `struct Alpha`, `fn with_branch`, `fn cannot_double_move`, `struct TypeWithDrop`, `fn drop`, `fn cannot_move_from_type_with_drop`, `fn borrower_propagation`, `fn b`, `struct Foo`, `fn not_consumed`, `fn issue_5405`. Explicit implementation blocks detected: `impl Drop for TypeWithDrop`, `impl S`. The test-relevant macro surface includes `unimplemented`, `println`, `assert_eq`, `format`. Attributes and lint controls include `#![warn(clippy::redundant_clone)]`, `#![allow(`, `#[allow(clippy::redundant_clone)]`, `#[expect(clippy::redundant_clone)]`, `#[derive(Clone)]`, `#[allow(clippy::clone_on_copy)]`, `#[derive(Debug, Clone)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `with_branch`, `cannot_double_move`, `drop`, `cannot_move_from_type_with_drop`, `borrower_propagation`, `b`, `not_consumed`, `issue_5405` and others isolate individual positive and negative cases. Named items `struct Alpha`, `struct TypeWithDrop`, `struct Foo`, `struct S`, `mod issue10074`, `enum MyEnum`, `mod issue13900` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `unimplemented`, `println`, `assert_eq`, `format` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::ffi::OsString;`, `use std::path::Path;`, `use std::convert::identity as id;`, `use std::mem::ManuallyDrop;`, `use std::sync::Arc;`, `use std::collections::HashMap;`, `use std::path::PathBuf;`, `use std::fmt::Display;`. Referenced standard or core types include `PathBuf`, `Path`, `Arc`, `String`, `OsString`, `HashMap`, `ManuallyDrop`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Pointer examples intentionally sit near unsafe or raw-pointer APIs; type inference and constness preservation are key to avoiding false positives.
- Panicking constructs often appear in macros or assertion forms, so lint span selection must distinguish direct panics from permitted control-flow examples.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::redundant_clone`, `clippy::drop_non_drop`, `clippy::implicit_clone`, `clippy::pathbuf_init_then_push`, `clippy::uninlined_format_args`, `clippy::unnecessary_literal_unwrap`, `clippy::clone_on_copy`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
