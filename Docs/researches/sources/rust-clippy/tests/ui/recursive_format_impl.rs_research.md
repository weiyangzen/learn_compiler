# Research: sources/rust-clippy/tests/ui/recursive_format_impl.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `recursive_format_impl`, `borrow_deref_ref`, `deref_addrof`, `inherent_to_string_shadow_display` and related cases. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/recursive_format_impl.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 334 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `struct A`, `fn fmt`, `trait B`, `struct C`, `fn to_string`, `enum D`, `struct G`, `struct H`, `struct H2`, `struct I`, `type Target`, `fn deref`. Explicit implementation blocks detected: `impl A`, `impl B for A`, `impl fmt::Display for A`, `impl C`, `impl fmt::Display for C`, `impl std::fmt::Display for D`, `impl std::fmt::Display for G`, `impl std::fmt::Display for H`. The test-relevant macro surface includes `write`. Attributes and lint controls include `#![warn(clippy::recursive_format_impl)]`, `#![allow(`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `fmt`, `fmt`, `fmt`, `fmt`, `fmt`, `to_string`, `fmt`, `fmt` and others isolate individual positive and negative cases. Named items `struct A`, `trait B`, `struct C`, `enum D`, `struct G`, `struct H`, `struct H2`, `struct I` and others provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `write` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::fmt;`. Referenced standard or core types include `Result`, `Vec`, `String`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::recursive_format_impl`, `clippy::borrow_deref_ref`, `clippy::deref_addrof`, `clippy::inherent_to_string_shadow_display`, `clippy::useless_borrows_in_formatting`, `clippy::to_string_in_format_args`, `clippy::uninlined_format_args`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
