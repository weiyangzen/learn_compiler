# Research: sources/rust-clippy/tests/ui/question_mark_used.rs

## Purpose
This file is a focused Rust Clippy UI test for the `question_mark_used` lint. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/question_mark_used.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 17 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn other_function`, `fn my_function`, `fn main`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes no macro invocations detected by the static scan. Attributes and lint controls include `#![allow(unreachable_code)]`, `#![allow(dead_code)]`, `#![warn(clippy::question_mark_used)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `other_function`, `my_function` isolate individual positive and negative cases. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes. Referenced standard or core types include `Option`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Machine-applicable suggestions are part of the contract; small span or applicability changes can break the fixable output.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::question_mark_used`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
