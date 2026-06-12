# Research: sources/rust/tests/rustdoc-html/elided-lifetime.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/elided-lifetime.rs` is a small Rust crate or auxiliary crate named by `elided-lifetime` with 44 source lines and 13 rustdoc test directives.

Source comments/doc comments identify the local concern as: rust-lang/rust#75225 / Since Rust 2018 we encourage writing out <'_> explicitly to make it clear / that borrowing is occurring. Make sure rustdoc is following the same idiom. / Ensure external paths in inlined docs also display elided lifetime.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(inline)]`.
Public surface under test: `function test1`, `function test2`, `function test3`, `function test4`, `struct Ref`, `extern crate bar`.
Rustdoc-test directives: aux-build:elided-lifetime.rs=1, has=6, matchesraw=6.
Representative checks: `//@ aux-build:elided-lifetime.rs`; `//@ has foo/fn.test1.html`; `//@ matchesraw - "Ref</a>&lt;'_&gt;"`; `//@ has foo/fn.test2.html`; `//@ matchesraw - "Ref</a>&lt;'_&gt;"`; `//@ has foo/fn.test3.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:elided-lifetime.rs`
- `extern crate bar`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `aux-build:elided-lifetime.rs` 1, `has` 6, `matchesraw` 6.
Observed generated pages include: `foo/fn.test1.html`, `foo/fn.test2.html`, `foo/fn.test3.html`, `foo/fn.test4.html`, `foo/bar/fn.test5.html`, `foo/bar/fn.test6.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
