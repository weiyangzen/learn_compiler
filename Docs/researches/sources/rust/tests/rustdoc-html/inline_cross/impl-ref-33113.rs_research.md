# Research: sources/rust/tests/rustdoc-html/inline_cross/impl-ref-33113.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/impl-ref-33113.rs` is a small Rust crate or auxiliary crate named by `impl-ref-33113` with 14 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/33113.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`.
Public surface under test: `re-export bar::Bar`.
Rustdoc-test directives: aux-build:issue-33113.rs=1, build-aux-docs=1, has=3, ignore-cross-compile=1.
Representative checks: `//@ aux-build:issue-33113.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has foobar/trait.Bar.html`; `//@ has - '//h3[@class="code-header"]' "for &'a char"`; `//@ has - '//h3[@class="code-header"]' "for Foo"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:issue-33113.rs`
- `//@ ignore-cross-compile`
- `extern crate bar`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-33113.rs` 1, `build-aux-docs` 1, `has` 3, `ignore-cross-compile` 1.
Observed generated pages include: `foobar/trait.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
