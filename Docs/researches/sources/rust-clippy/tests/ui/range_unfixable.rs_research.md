# Research: sources/rust-clippy/tests/ui/range_unfixable.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `useless_vec`, `range_zip_with_len`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/range_unfixable.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 14 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn main`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `vec`. Attributes and lint controls include `#![allow(clippy::useless_vec)]`, `#[warn(clippy::range_zip_with_len)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Macro invocations including `vec` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes. Referenced standard or core types include `Vec`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Machine-applicable suggestions are part of the contract; small span or applicability changes can break the fixable output.

## Test/build signals
Compiletest directives present in the source: `//@no-rustfix`. The active Clippy lint configuration mentions `clippy::useless_vec`, `clippy::range_zip_with_len`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
