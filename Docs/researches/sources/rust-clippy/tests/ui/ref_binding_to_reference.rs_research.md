# Research: sources/rust-clippy/tests/ui/ref_binding_to_reference.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `ref_binding_to_reference`, `needless_borrowed_reference`, `explicit_auto_deref`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/ref_binding_to_reference.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 96 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn f1`, `fn main`, `fn f2`, `trait T1`, `fn f`, `struct S`, `fn check_expect_suppression`. Explicit implementation blocks detected: `impl T1 for S`. The test-relevant macro surface includes `m3`, `m2`. Attributes and lint controls include `#![warn(clippy::ref_binding_to_reference)]`, `#![allow(clippy::needless_borrowed_reference, clippy::explicit_auto_deref)]`, `#[allow(dead_code)]`, `#[expect(clippy::ref_binding_to_reference)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `f1`, `f2`, `f`, `f`, `check_expect_suppression` isolate individual positive and negative cases. Named items `trait T1`, `struct S` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `m3`, `m2` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes. Referenced standard or core types include `String`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Machine-applicable suggestions are part of the contract; small span or applicability changes can break the fixable output.

## Test/build signals
Compiletest directives present in the source: `//@no-rustfix`. The active Clippy lint configuration mentions `clippy::ref_binding_to_reference`, `clippy::needless_borrowed_reference`, `clippy::explicit_auto_deref`. `run-rustfix` means this file also validates the emitted automatic fix against the source. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
