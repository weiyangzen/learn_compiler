# Research: sources/rust-clippy/tests/ui/redundant_pub_crate.rs

## Purpose
This file is a focused Rust Clippy UI test for the `redundant_pub_crate` lint. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/redundant_pub_crate.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 160 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `mod m1`, `fn f`, `fn g`, `fn h`, `mod m1_1`, `mod m1_2`, `mod m1_3`, `mod m2`, `mod m2_1`, `mod m2_2`, `mod m2_3`, `mod m3`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `external`. Attributes and lint controls include `#![allow(dead_code)]`, `#![warn(clippy::redundant_pub_crate)]`, `#[rustfmt::skip]`, `#[allow(unused_macros)]`, `#[allow(unused_imports)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `f`, `g`, `h`, `f`, `g`, `h`, `f`, `g` and others isolate individual positive and negative cases. Named items `mod m1`, `mod m1_1`, `mod m1_2`, `mod m1_3`, `mod m2`, `mod m2_1`, `mod m2_2`, `mod m2_3` and others provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `external` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes. Compiletest auxiliary dependencies are declared with `//@aux-build:proc_macros.rs`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- As a UI regression test, the main risk is diagnostic drift: renamed lints, changed spans, or suggestion wording can invalidate expected output even when the Rust code still compiles.

## Test/build signals
Compiletest directives present in the source: `//@aux-build:proc_macros.rs`. The active Clippy lint configuration mentions `clippy::redundant_pub_crate`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
