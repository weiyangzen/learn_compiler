# Research: sources/rust/tests/rustdoc-html/intra-doc-crate/self.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc-crate/self.rs` is a small Rust crate or auxiliary crate named by `self` with 10 source lines and 5 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `re-export cross_crate_self::S`.
Rustdoc-test directives: aux-build:self.rs=1, build-aux-docs=1, has=3.
Representative checks: `//@ aux-build:self.rs`; `//@ build-aux-docs`; `//@ has self/struct.S.html '//a[@href="struct.S.html#method.f"]' "Self::f"`; `//@ has self/struct.S.html '//a[@href="struct.S.html"]' "Self"`; `//@ has self/struct.S.html '//a[@href="../cross_crate_self/index.html"]' "crate"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:self.rs`
- `extern crate cross_crate_self`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:self.rs` 1, `build-aux-docs` 1, `has` 3.
Observed generated pages include: `self/struct.S.html`, `struct.S.html`, `../cross_crate_self/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
