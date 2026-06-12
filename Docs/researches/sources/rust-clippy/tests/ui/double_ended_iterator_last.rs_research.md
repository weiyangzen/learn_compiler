# Research: sources/rust-clippy/tests/ui/double_ended_iterator_last.rs

## Purpose

`sources/rust-clippy/tests/ui/double_ended_iterator_last.rs` tests `double_ended_iterator_last`, warning when `.last()` is called on a double-ended iterator where `.next_back()` is cheaper.

## Important APIs/Data Structures

Important constructs in this fixture include ranges, slices, vectors, iterator adapters, custom iterators, and double-ended versus non-double-ended chains. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the test calls `.last()` across iterator pipelines and annotates only pipelines that still implement `DoubleEndedIterator`. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::double_ended_iterator_last`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
