# Research: sources/rust-clippy/tests/ui/repeat_vec_with_capacity_nostd.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `repeat_vec_with_capacity`, `manual_repeat_n`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/repeat_vec_with_capacity_nostd.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 11 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn nostd`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes no macro invocations detected by the static scan. Attributes and lint controls include `#![warn(clippy::repeat_vec_with_capacity)]`, `#![allow(clippy::manual_repeat_n)]`, `#![no_std]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
There is no ordinary runtime entry point in the source; compiletest builds the crate or auxiliary crate to exercise static lint behavior. Helper functions such as `nostd` isolate individual positive and negative cases. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use core::iter;`, `use alloc::vec::Vec;`. External crate declarations: `alloc`. `#![no_std]` removes the standard library dependency and forces core-compatible lint handling. Referenced standard or core types include `Vec`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- The crate is `no_std`, so lint changes must not assume `std` paths or allocation-only APIs are available.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::repeat_vec_with_capacity`, `clippy::manual_repeat_n`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
