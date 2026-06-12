# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/attributes.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/attributes.rs` is a small Rust crate or auxiliary crate named by `attributes` with 12 source lines and 0 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#[unsafe(no_mangle)]`, `#[unsafe(link_section = "__TEXT,__here")]`, `#[unsafe(export_name = "exonym")]`, `#[non_exhaustive]`.
Public surface under test: `function no_mangle`, `function link_section`, `function export_name`, `struct NonExhaustive`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
