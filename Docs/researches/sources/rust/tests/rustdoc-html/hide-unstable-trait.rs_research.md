# Research: sources/rust/tests/rustdoc-html/hide-unstable-trait.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/hide-unstable-trait.rs` is a small Rust crate or auxiliary crate named by `hide-unstable-trait` with 12 source lines and 3 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(private_trait)]`, `#[doc(inline)]`.
Public surface under test: `re-export unstable_trait::Foo`.
Rustdoc-test directives: aux-build:unstable-trait.rs=1, hasraw=2.
Representative checks: `//@ aux-build:unstable-trait.rs`; `//@ hasraw foo/struct.Foo.html 'bar'`; `//@ hasraw foo/struct.Foo.html 'bar2'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:unstable-trait.rs`
- `extern crate unstable_trait`
- unstable feature gate `private_trait`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `aux-build:unstable-trait.rs` 1, `hasraw` 2.
Observed generated pages include: `foo/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
