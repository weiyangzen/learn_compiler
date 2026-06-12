# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/module.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/module.rs` is a small Rust crate or auxiliary crate named by `module` with 9 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `re-export module_inner::bar`.
Rustdoc-test directives: aux-build:=1, build-aux-docs=1, has=2.
Representative checks: `//@ aux-build: module.rs`; `//@ build-aux-docs`; `//@ has 'module/bar/index.html' '//a[@href="../../module_inner/trait.SomeTrait.html"]' 'SomeTrait'`; `//@ has 'module/bar/index.html' '//a[@href="../../module_inner/struct.SomeType.html"]' 'SomeType'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build: module.rs`
- `extern crate module_inner`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:` 1, `build-aux-docs` 1, `has` 2.
Observed generated pages include: `module/bar/index.html`, `../../module_inner/trait.SomeTrait.html`, `../../module_inner/struct.SomeType.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
