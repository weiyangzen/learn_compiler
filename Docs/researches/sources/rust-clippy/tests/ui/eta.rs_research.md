# Research: sources/rust-clippy/tests/ui/eta.rs

## Purpose

`sources/rust-clippy/tests/ui/eta.rs` tests redundant closure/eta-reduction style lints in a standard-library context.

## Important APIs/Data Structures

Important constructs in this fixture include closures that simply call functions or methods, iterator adapters, function pointers, generics, and `std` APIs. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the source passes closures to higher-order functions and annotates closures that can be replaced by the called function path. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::redundant_closure`, `clippy::redundant_closure_for_method_calls`, `clippy::needless_borrow`, `clippy::needless_option_as_deref`, `clippy::needless_pass_by_value`, `clippy::no_effect`, `clippy::option_map_unit_fn`, `clippy::redundant_closure_call`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
