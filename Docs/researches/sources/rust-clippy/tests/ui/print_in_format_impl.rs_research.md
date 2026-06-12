# Research: sources/rust-clippy/tests/ui/print_in_format_impl.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `print_literal`, `write_literal`, `print_in_format_impl`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/print_in_format_impl.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 72 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `struct Foo`, `fn fmt`, `static WORKS_WITH_NESTED_ITEMS`, `struct UnnamedFormatter`, `fn main`. Explicit implementation blocks detected: `impl Debug for Foo`, `impl Display for Foo`, `impl Debug for UnnamedFormatter`. The test-relevant macro surface includes `println`, `print`, `eprint`, `eprintln`, `nested`, `write`, `writeln`, `indirect`. Attributes and lint controls include `#![allow(unused, clippy::print_literal, clippy::write_literal)]`, `#![warn(clippy::print_in_format_impl)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `fmt`, `fmt`, `fmt` isolate individual positive and negative cases. Named items `struct Foo`, `static WORKS_WITH_NESTED_ITEMS`, `struct UnnamedFormatter` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `println`, `print`, `eprint`, `eprintln`, `nested`, `write`, `writeln`, `indirect` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::fmt::{Debug, Display, Error, Formatter};`. Referenced standard or core types include `Result`, `Error`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Result-returning examples must preserve error types and short-circuit behavior when suggestions introduce `?` or combinators.

## Test/build signals
Compiletest directives present in the source: `//@no-rustfix`. The active Clippy lint configuration mentions `clippy::print_literal`, `clippy::write_literal`, `clippy::print_in_format_impl`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
