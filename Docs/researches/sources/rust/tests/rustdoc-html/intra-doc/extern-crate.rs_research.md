# Research: sources/rust/tests/rustdoc-html/intra-doc/extern-crate.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/extern-crate.rs` is a small Rust crate or auxiliary crate named by `extern-crate` with 10 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: When loading `extern crate` statements, we would pull in their docs at the same time, even / though they would never actually get displayed. This tripped intra-doc-link resolution failures, / for items that aren't under our control, and not actually getting documented!.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: aux-build:intra-link-extern-crate.rs=1.
Representative checks: `//@ aux-build:intra-link-extern-crate.rs`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:intra-link-extern-crate.rs`
- `extern crate inner`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:intra-link-extern-crate.rs` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
