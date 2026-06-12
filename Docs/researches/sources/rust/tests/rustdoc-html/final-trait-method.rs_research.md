# Research: sources/rust/tests/rustdoc-html/final-trait-method.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/final-trait-method.rs` is a small Rust crate or auxiliary crate named by `final-trait-method` with 23 source lines and 10 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(final_associated_functions)]`.
Public surface under test: `struct Foo`, `trait Item`.
Implementation blocks under test: `impl Item for Foo`.
Rustdoc-test directives: !has=5, has=5.
Representative checks: `//@ has final_trait_method/trait.Item.html`; `//@ has - '//*[@id="method.foo"]' 'final fn foo()'`; `//@ !has - '//*[@id="method.foo"]' 'default fn foo()'`; `//@ has - '//*[@id="method.bar"]' 'fn bar()'`; `//@ !has - '//*[@id="method.bar"]' 'default fn bar()'`; `//@ !has - '//*[@id="method.bar"]' 'final fn bar()'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `final_associated_functions`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 5, `has` 5.
Observed generated pages include: `final_trait_method/trait.Item.html`, `final_trait_method/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
