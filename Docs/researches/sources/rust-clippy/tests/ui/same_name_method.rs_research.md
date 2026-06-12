# Research: sources/rust-clippy/tests/ui/same_name_method.rs

## Purpose
This file is a focused Rust Clippy UI test for the `same_name_method` lint. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/same_name_method.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 132 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `trait T1`, `fn foo`, `trait T2`, `mod should_lint`, `mod test_basic_case`, `struct S`, `mod test_derive`, `fn clone`, `mod with_generic`, `mod default_method`, `mod multiple_conflicting_traits`, `mod should_not_lint`. Explicit implementation blocks detected: `impl S`, `impl T1 for S`, `impl S<U>`, `impl T1 for S<U>`, `impl T2 for S`, `impl T3 for S`. The test-relevant macro surface includes no macro invocations detected by the static scan. Attributes and lint controls include `#![warn(clippy::same_name_method)]`, `#![allow(dead_code, non_camel_case_types)]`, `#[derive(Clone)]`, `#[expect(clippy::same_name_method)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `foo`, `foo`, `foo`, `foo`, `clone`, `foo`, `foo`, `foo` and others isolate individual positive and negative cases. Named items `trait T1`, `trait T2`, `mod should_lint`, `mod test_basic_case`, `struct S`, `mod test_derive`, `struct S`, `mod with_generic` and others provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use crate::T1;`, `use crate::{T1, T2};`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::same_name_method`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
