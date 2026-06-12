# Research: sources/rust/tests/rustdoc-html/index-page.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/index-page.rs` is a small Rust crate or auxiliary crate named by `index-page` with 12 source lines and 7 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Foo`.
Rustdoc-test directives: aux-build:all-item-types.rs=1, build-aux-docs=1, compile-flags:=1, has=4.
Representative checks: `//@ aux-build:all-item-types.rs`; `//@ build-aux-docs`; `//@ compile-flags: -Z unstable-options --enable-index-page`; `//@ has foo/../index.html`; `//@ has - '//h1' 'List of all crates'`; `//@ has - '//ul[@class="all-items"]//a[@href="foo/index.html"]' 'foo'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ aux-build:all-item-types.rs`
- `//@ compile-flags: -Z unstable-options --enable-index-page`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `aux-build:all-item-types.rs` 1, `build-aux-docs` 1, `compile-flags:` 1, `has` 4.
Observed generated pages include: `foo/../index.html`, `foo/index.html`, `all_item_types/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
