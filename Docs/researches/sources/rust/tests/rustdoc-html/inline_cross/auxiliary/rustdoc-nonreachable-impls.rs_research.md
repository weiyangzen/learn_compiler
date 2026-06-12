# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/rustdoc-nonreachable-impls.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/rustdoc-nonreachable-impls.rs` is a small Rust crate or auxiliary crate named by `rustdoc-nonreachable-impls` with 35 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: should be shown / these should not be shown / should be shown / these should only be shown if they're re-exported correctly.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(hidden)]`.
Public surface under test: `struct Foo`, `struct Wibble`, `struct Wobble`, `trait Woof`, `trait Bark`, `trait Bar`, `trait Qux`, `module hidden`.
Implementation blocks under test: `impl ::Woof for ::Foo`, `impl Bar for ::Foo`, `impl Bar for Wibble`, `impl ::Bark for Wibble`, `impl ::Woof for Wibble`, `impl ::Bark for ::Foo`, `impl Qux for ::Foo`, `impl Qux for Wobble`, `impl ::Bark for Wobble`, `impl ::Woof for Wobble`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
