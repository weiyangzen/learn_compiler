# Research: sources/rust-clippy/tests/ui/empty_loop_no_std.rs

## Purpose

`sources/rust-clippy/tests/ui/empty_loop_no_std.rs` validates empty-loop lint behavior in `#![no_std]` code.

## Important APIs/Data Structures

Important constructs in this fixture include no-std crate attributes, panic/lang hooks if present, empty loops, and core hint alternatives. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the no-std fixture ensures diagnostics and suggestions do not assume `std` is available. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

`#![no_std]` is active, so dependencies are limited to `core`/`alloc` plus local runtime hooks where declared. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::empty_loop`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
