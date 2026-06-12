# Research: sources/rust-clippy/tests/ui/replace_box.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `replace_box`, `needless_late_init`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/replace_box.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 143 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn with_default`, `fn with_sized`, `fn with_unsized`, `fn main`, `fn issue15951`, `struct Foo`, `fn embedded_body`, `static R`, `fn field`, `struct T`, `fn new`, `struct S`. Explicit implementation blocks detected: `impl T`. The test-relevant macro surface includes `create_default`, `create_zero_box`, `same`, `mac`. Attributes and lint controls include `#![warn(clippy::replace_box)]`, `#[allow(clippy::needless_late_init)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `with_default`, `with_sized`, `with_unsized`, `issue15951`, `embedded_body`, `field`, `new` isolate individual positive and negative cases. Named items `struct Foo`, `static R`, `struct T`, `struct S`, `struct Q` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `create_default`, `create_zero_box`, `same`, `mac` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes. Referenced standard or core types include `String`, `Box`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::replace_box`, `clippy::needless_late_init`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
