# Research: sources/rust/tests/rustdoc-html/intra-doc/external-traits.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/external-traits.rs` is a small Rust crate or auxiliary crate named by `external-traits` with 13 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: using a trait that has intra-doc links on it from another crate (whether re-exporting or just / implementing it) used to give spurious resolution failure warnings.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "outer"]`, `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `re-export intra_links_external_traits::ThisTrait`.
Rustdoc-test directives: aux-build:intra-links-external-traits.rs=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:intra-links-external-traits.rs`; `//@ ignore-cross-compile`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:intra-links-external-traits.rs`
- `//@ ignore-cross-compile`
- `extern crate intra_links_external_traits`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:intra-links-external-traits.rs` 1, `ignore-cross-compile` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
