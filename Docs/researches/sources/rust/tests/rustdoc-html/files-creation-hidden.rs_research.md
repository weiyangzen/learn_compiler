# Research: sources/rust/tests/rustdoc-html/files-creation-hidden.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/files-creation-hidden.rs` is a small Rust crate or auxiliary crate named by `files-creation-hidden` with 25 source lines and 7 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foo"]`, `#[doc(hidden)]`, `#[doc(hidden)]`, `#[doc(hidden)]`, `#[doc(hidden)]`.
Public surface under test: `struct Foo`, `module foo`, `re-export crate::Foo as Bar`, `re-export crate::Foo as Baz`, `re-export crate::foo as bar`, `re-export crate::foo as baz`.
Rustdoc-test directives: !has=6, files=1.
Representative checks: `//@ files foo '["index.html", "all.html", "sidebar-items.js"]'`; `//@ !has "foo/struct.Foo.html"`; `//@ !has "foo/struct.Bar.html"`; `//@ !has "foo/struct.Baz.html"`; `//@ !has "foo/foo/index.html"`; `//@ !has "foo/bar/index.html"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 6, `files` 1.
Observed generated pages include: `index.html`, `all.html`, `foo/struct.Foo.html`, `foo/struct.Bar.html`, `foo/struct.Baz.html`, `foo/foo/index.html`, `foo/bar/index.html`, `foo/baz/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
