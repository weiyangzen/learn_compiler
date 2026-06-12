# Research: sources/rust-clippy/tests/ui/disallowed_script_idents.rs

## Purpose

`sources/rust-clippy/tests/ui/disallowed_script_idents.rs` tests `disallowed_script_idents`, which rejects identifiers written with scripts configured as disallowed.

## Important APIs/Data Structures

Important constructs in this fixture include Unicode identifiers, script-specific variable names, crate-level lint configuration comments, and a minimal `main`. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the file declares bindings using multiple writing systems and annotates identifiers expected to trip the script filter while keeping ordinary ASCII identifiers as controls. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::disallowed_script_idents`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
