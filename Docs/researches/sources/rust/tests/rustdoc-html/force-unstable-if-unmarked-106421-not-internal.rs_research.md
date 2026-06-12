# Research: sources/rust/tests/rustdoc-html/force-unstable-if-unmarked-106421-not-internal.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/force-unstable-if-unmarked-106421-not-internal.rs` is a small Rust crate or auxiliary crate named by `force-unstable-if-unmarked-106421-not-internal` with 12 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: This is the version where a non-compiler-internal crate inlines a compiler-internal one. / In this case, the item shouldn't be documented, because regular users can't get at it. / https://github.com/rust-lang/rust/issues/106421.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="bar"]`.
Public surface under test: `re-export foo::FatalError`.
Rustdoc-test directives: !has=1, aux-build:issue-106421-force-unstable.rs=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:issue-106421-force-unstable.rs`; `//@ ignore-cross-compile`; `//@ !has bar/struct.FatalError.html '//*[@id="method.raise"]' 'fn raise'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:issue-106421-force-unstable.rs`
- `//@ ignore-cross-compile`
- `extern crate foo`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 1, `aux-build:issue-106421-force-unstable.rs` 1, `ignore-cross-compile` 1.
Observed generated pages include: `bar/struct.FatalError.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
