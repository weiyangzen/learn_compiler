# Research: sources/rust/tests/rustdoc-html/glob-shadowing.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/glob-shadowing.rs` is a small Rust crate or auxiliary crate named by `glob-shadowing` with 89 source lines and 12 rustdoc test directives.

Source comments/doc comments identify the local concern as: this should be shadowed by sub2::describe / sub1::describe1 / this should be shadowed by mod::prelude / sub1::prelude / this should *not* be shadowed, because sub1::Foo and mod::Foo are in different namespaces.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(inline)]`, `#[doc(inline)]`, `#[doc(inline)]`, `#[doc(inline)]`.
Public surface under test: `function describe`, `function describe2`, `function Foo`, `struct Foo`, `constant X`, `module prelude`, `module inner`, `re-export super::*`, `re-export sub2::describe`, `re-export sub1::*`, `re-export sub3::*`, `re-export sub4::inner::*`.
Rustdoc-test directives: !has=2, count=1, has=9.
Representative checks: `//@ has 'glob_shadowing/index.html'`; `//@ count - '//dt' 7`; `//@ !has - '//dd' 'sub1::describe1'`; `//@ has - '//dd' 'sub2::describe'`; `//@ has - '//dd' 'sub1::describe2'`; `//@ !has - '//dd' 'sub1::prelude'`.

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

Directive mix: `!has` 2, `count` 1, `has` 9.
Observed generated pages include: `glob_shadowing/index.html`, `glob_shadowing/fn.describe.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
