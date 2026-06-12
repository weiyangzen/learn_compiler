# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/additional_doc.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/additional_doc.rs` is a small Rust crate or auxiliary crate named by `additional-doc` with 11 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: This is an [`Rng`]..

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `re-export my_rand::Rng`.
Rustdoc-test directives: aux-build:additional_doc.rs=1, build-aux-docs=1, has=2.
Representative checks: `//@ aux-build:additional_doc.rs`; `//@ build-aux-docs`; `//@ has 'additional_doc/trait.Rng.html' '//a[@href="trait.Rng.html"]' 'Rng'`; `//@ has 'additional_doc/trait.Rng.html' '//a[@href="../my_rand/trait.RngCore.html"]' 'RngCore'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:additional_doc.rs`
- `extern crate my_rand`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:additional_doc.rs` 1, `build-aux-docs` 1, `has` 2.
Observed generated pages include: `additional_doc/trait.Rng.html`, `trait.Rng.html`, `../my_rand/trait.RngCore.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
