# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/hidden.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/hidden.rs` is a small Rust crate or auxiliary crate named by `hidden` with 11 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: tests https://github.com/rust-lang/rust/issues/73363.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `re-export hidden_dep::future::{ready, Ready}`.
Rustdoc-test directives: aux-build:hidden.rs=1, build-aux-docs=1, has=1.
Representative checks: `//@ aux-build:hidden.rs`; `//@ build-aux-docs`; `//@ has 'hidden/struct.Ready.html' '//a/@href' 'fn.ready.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:hidden.rs`
- `extern crate hidden_dep`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:hidden.rs` 1, `build-aux-docs` 1, `has` 1.
Observed generated pages include: `hidden/struct.Ready.html`, `fn.ready.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
