# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/submodule-outer.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/submodule-outer.rs` is a small Rust crate or auxiliary crate named by `submodule-outer` with 17 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: from https://github.com/rust-lang/rust/issues/60883 / NOTE: we re-exported both `Foo` and `Bar` here, / NOTE: so they are inlined and therefore we link to the current module..

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `module bar`, `re-export ::bar_::Bar`, `re-export ::bar_::{Foo, Baz}`.
Rustdoc-test directives: aux-build:submodule-outer.rs=1, edition:2018=1, has=2.
Representative checks: `//@ aux-build:submodule-outer.rs`; `//@ edition:2018`; `//@ has 'submodule_outer/trait.Foo.html' '//a[@href="bar/trait.Bar.html"]' 'Bar'`; `//@ has 'submodule_outer/trait.Foo.html' '//a[@href="trait.Baz.html"]' 'Baz'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:submodule-outer.rs`
- `//@ edition:2018`
- `extern crate bar`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:submodule-outer.rs` 1, `edition:2018` 1, `has` 2.
Observed generated pages include: `submodule_outer/trait.Foo.html`, `bar/trait.Bar.html`, `trait.Baz.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
