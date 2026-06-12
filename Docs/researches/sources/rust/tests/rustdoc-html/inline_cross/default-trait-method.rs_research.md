# Research: sources/rust/tests/rustdoc-html/inline_cross/default-trait-method.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/default-trait-method.rs` is a small Rust crate or auxiliary crate named by `default-trait-method` with 21 source lines and 14 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `re-export foo::Item`, `re-export foo::Foo`.
Rustdoc-test directives: !has=5, aux-build:default-trait-method.rs=1, has=8.
Representative checks: `//@ aux-build:default-trait-method.rs`; `//@ has default_trait_method/trait.Item.html`; `//@ has - '//*[@id="tymethod.foo"]' 'fn foo()'`; `//@ !has - '//*[@id="tymethod.foo"]' 'default fn foo()'`; `//@ has - '//*[@id="tymethod.bar"]' 'fn bar()'`; `//@ !has - '//*[@id="tymethod.bar"]' 'default fn bar()'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:default-trait-method.rs`
- `extern crate foo`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 5, `aux-build:default-trait-method.rs` 1, `has` 8.
Observed generated pages include: `default_trait_method/trait.Item.html`, `default_trait_method/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
