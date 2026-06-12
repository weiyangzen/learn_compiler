# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/impl_trait_aux.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/impl_trait_aux.rs` is a small Rust crate or auxiliary crate named by `impl-trait-aux` with 36 source lines and 1 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `function func`, `function func2`, `function func3`, `function func4`, `function func5`, `function method`, `struct Foo`, `trait Other`, `trait Auxiliary`.
Implementation blocks under test: `impl Foo`.
Rustdoc-test directives: edition:2018=1.
Representative checks: `//@ edition:2018`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ edition:2018`
- `use std::ops::Deref`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `edition:2018` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
