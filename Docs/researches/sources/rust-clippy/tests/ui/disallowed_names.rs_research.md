# Research: sources/rust-clippy/tests/ui/disallowed_names.rs

## Purpose

`sources/rust-clippy/tests/ui/disallowed_names.rs` exercises `disallowed_names`, the configurable lint for placeholder names such as `foo`, `bar`, and `baz`.

## Important APIs/Data Structures

Important constructs in this fixture include function parameters, locals, references, nested functions, proc-macro spans, tuple/struct patterns, closures, and lint allows for unrelated naming lints. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the test declares identifiers in many binding positions and marks the disallowed ones while checking that macro-generated names and allowed contexts are handled correctly. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macros.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::needless_ifs`, `clippy::similar_names`, `clippy::single_match`, `clippy::toplevel_ref_arg`, `clippy::disallowed_names`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
