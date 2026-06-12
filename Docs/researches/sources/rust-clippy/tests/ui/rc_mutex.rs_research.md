# Research: sources/rust-clippy/tests/ui/rc_mutex.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `rc_mutex`, `disallowed_names`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/rc_mutex.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 42 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `struct MyStructWithPrivItem`, `struct MyStructWithPubItem`, `struct SubT`, `enum MyEnum`, `fn test1`, `fn test2`, `fn test3`, `fn pub_test1`, `fn pub_test2`, `fn pub_test3`, `fn main`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes no macro invocations detected by the static scan. Attributes and lint controls include `#![warn(clippy::rc_mutex)]`, `#![allow(unused, clippy::disallowed_names)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `test1`, `test2`, `test3`, `pub_test1`, `pub_test2`, `pub_test3` isolate individual positive and negative cases. Named items `struct MyStructWithPrivItem`, `struct MyStructWithPubItem`, `struct SubT`, `enum MyEnum` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::rc::Rc;`, `use std::sync::Mutex;`. Referenced standard or core types include `Rc`, `Mutex`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::rc_mutex`, `clippy::disallowed_names`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
