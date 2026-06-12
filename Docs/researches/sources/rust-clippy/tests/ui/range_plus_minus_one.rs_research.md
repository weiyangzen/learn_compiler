# Research: sources/rust-clippy/tests/ui/range_plus_minus_one.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `range_minus_one`, `range_plus_one`, `iter_with_drain`, `useless_conversion`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/range_plus_minus_one.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 195 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn f`, `fn main`, `const ONE`, `fn take_arg`, `fn take_args`, `struct S`, `fn take_arg_and_struct`, `fn no_index_by_range_inclusive`, `type Output`, `fn index`, `fn no_index_mut_with_switched_range`, `fn index_mut`. Explicit implementation blocks detected: `impl Index<Range<usize>> for S`, `impl IndexMut<Range<usize>> for S`, `impl Index<RangeInclusive<usize>> for S`. The test-relevant macro surface includes `println`, `macro_plus_one`, `macro_minus_one`, `assert_eq`, `test`. Attributes and lint controls include `#![warn(clippy::range_minus_one, clippy::range_plus_one)]`, `#![allow(unused_parens)]`, `#![allow(clippy::iter_with_drain)]`, `#[allow(clippy::useless_conversion)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `f`, `take_arg`, `take_args`, `take_arg_and_struct`, `no_index_by_range_inclusive`, `index`, `no_index_mut_with_switched_range`, `index` and others isolate individual positive and negative cases. Named items `const ONE`, `struct S`, `struct S`, `type Output`, `struct S`, `type Output`, `type Output` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `println`, `macro_plus_one`, `macro_minus_one`, `assert_eq`, `test` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::ops::{Index, IndexMut, Range, RangeBounds, RangeInclusive};`. Referenced standard or core types include `Vec`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::range_minus_one`, `clippy::range_plus_one`, `clippy::iter_with_drain`, `clippy::useless_conversion`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
