# Research: sources/rust-clippy/tests/ui/endian_bytes.rs

## Purpose

`sources/rust-clippy/tests/ui/endian_bytes.rs` covers endian-byte conversion lints that prefer integer methods over manual byte-array assembly or extraction.

## Important APIs/Data Structures

Important constructs in this fixture include integer primitives, `to_ne_bytes`, `from_ne_bytes`, `to_le_bytes`, `from_be_bytes`, shifts, masks, arrays, and slices. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the test writes manual endian conversions and annotates patterns equivalent to standard byte conversion APIs. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::diverging_sub_expression`, `clippy::host_endian_bytes`, `clippy::little_endian_bytes`, `clippy::big_endian_bytes`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
