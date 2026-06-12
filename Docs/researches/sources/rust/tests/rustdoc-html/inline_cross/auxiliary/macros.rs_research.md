# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/macros.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/macros.rs` is a small Rust crate or auxiliary crate named by `macros` with 11 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: docs for my_macro.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(staged_api)]`, `#![stable(feature = "rust1", since = "1.0.0")]`, `#[unstable(feature = "macro_test", issue = "none")]`, `#[deprecated(since = "1.2.3", note = "text")]`, `#[macro_export]`.
Public surface under test: `macro my_macro`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

## Dependencies

- unstable feature gate `staged_api`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
