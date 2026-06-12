# Research: sources/rust-clippy/tests/ui/readonly_write_lock.rs

## Purpose
This file is a focused Rust Clippy UI test for the `readonly_write_lock` lint. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/readonly_write_lock.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 50 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn mutate_i32`, `fn accept_i32`, `fn main`, `fn issue12733`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `dbg`. Attributes and lint controls include `#![warn(clippy::readonly_write_lock)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `mutate_i32`, `accept_i32`, `issue12733` isolate individual positive and negative cases. Macro invocations including `dbg` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::sync::RwLock;`. Referenced standard or core types include `RwLock`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::readonly_write_lock`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
