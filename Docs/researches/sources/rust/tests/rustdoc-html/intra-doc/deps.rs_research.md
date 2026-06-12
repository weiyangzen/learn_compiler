# Research: sources/rust/tests/rustdoc-html/intra-doc/deps.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/deps.rs` is a small Rust crate or auxiliary crate named by `deps` with 24 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: Checks that links to crates are correctly generated and only existing crates / have a link generated. / Regression test for <https://github.com/rust-lang/rust/issues/137857>. / This one is to ensure that we don't link to any item we see which has / an external html root URL unless it actually exists..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![expect(rustdoc::broken_intra_doc_links)]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: aux-build:=1, compile-flags:=3, count=1, has=2.
Representative checks: `//@ compile-flags: --document-private-items -Z unstable-options`; `//@ compile-flags: --extern-html-root-url=empty=https://empty.example/`; `//@ compile-flags: --extern-html-root-url=non_existent=https://non-existent.example/`; `//@ aux-build: empty.rs`; `//@ has 'foo/index.html'`; `//@ has - '//a[@href="https://empty.example/empty/index.html"]' 'empty'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags: --document-private-items -Z unstable-options`
- `//@ compile-flags: --extern-html-root-url=empty=https://empty.example/`
- `//@ compile-flags: --extern-html-root-url=non_existent=https://non-existent.example/`
- `//@ aux-build: empty.rs`
- `extern crate empty`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:` 1, `compile-flags:` 3, `count` 1, `has` 2.
Observed generated pages include: `foo/index.html`, `//empty.example/empty/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
