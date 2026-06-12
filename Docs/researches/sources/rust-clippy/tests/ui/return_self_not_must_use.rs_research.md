# Research: sources/rust-clippy/tests/ui/return_self_not_must_use.rs

## Purpose
This file is a focused Rust Clippy UI test for the `return_self_not_must_use` lint. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/return_self_not_must_use.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 64 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `struct Bar`, `trait Whatever`, `fn what`, `fn what2`, `fn not_new`, `fn foo`, `fn bar`, `fn foo2`, `fn foo3`, `fn foo4`, `struct Foo`. Explicit implementation blocks detected: `impl Bar`, `impl Whatever for Bar`, `impl Foo`. The test-relevant macro surface includes `here`. Attributes and lint controls include `#![crate_type = "lib"]`, `#![warn(clippy::return_self_not_must_use)]`, `#[derive(Clone)]`, `#[must_use]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
There is no ordinary runtime entry point in the source; compiletest builds the crate or auxiliary crate to exercise static lint behavior. Helper functions such as `what`, `what2`, `not_new`, `foo`, `bar`, `foo2`, `foo3`, `foo4` and others isolate individual positive and negative cases. Named items `struct Bar`, `trait Whatever`, `struct Foo` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `here` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::return_self_not_must_use`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
