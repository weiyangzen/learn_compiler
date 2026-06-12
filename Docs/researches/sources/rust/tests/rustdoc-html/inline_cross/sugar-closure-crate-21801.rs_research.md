# Research: sources/rust/tests/rustdoc-html/inline_cross/sugar-closure-crate-21801.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/sugar-closure-crate-21801.rs` is a small Rust crate or auxiliary crate named by `sugar-closure-crate-21801` with 13 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/21801 / 'fn new<F>(f: F) -> Foowhere F: FnMut() -> i32'.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_21801"]`.
Public surface under test: `re-export issue_21801::Foo`.
Rustdoc-test directives: aux-build:issue-21801.rs=1, has=2, ignore-cross-compile=1.
Representative checks: `//@ aux-build:issue-21801.rs`; `//@ ignore-cross-compile`; `//@ has issue_21801/struct.Foo.html`; `//@ has - '//*[@id="method.new"]' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:issue-21801.rs`
- `//@ ignore-cross-compile`
- `extern crate issue_21801`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-21801.rs` 1, `has` 2, `ignore-cross-compile` 1.
Observed generated pages include: `issue_21801/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
