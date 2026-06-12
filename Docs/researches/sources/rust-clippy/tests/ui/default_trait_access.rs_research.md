# Research: sources/rust-clippy/tests/ui/default_trait_access.rs

## Purpose

`sources/rust-clippy/tests/ui/default_trait_access.rs` checks `default_trait_access`, which prefers concrete-type defaults like `String::default()` over trait-qualified `Default::default()` when the target type is known.

## Important APIs/Data Structures

Important constructs in this fixture include `Default`, alias `D2`, modules `std::default` and `std::string`, generic factory helpers, derived default structs, arrays, tuples, and proc-macro span helpers. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

`main` and helper methods invoke default through trait paths, aliases, concrete types, generic functions, and macro spans so the lint can distinguish trait access from acceptable concrete or generic use. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macros.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::default_trait_access`, `clippy::uninlined_format_args`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
