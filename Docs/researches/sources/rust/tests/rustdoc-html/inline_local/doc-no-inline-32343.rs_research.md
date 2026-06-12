# Research: sources/rust/tests/rustdoc-html/inline_local/doc-no-inline-32343.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/doc-no-inline-32343.rs` is a small Rust crate or auxiliary crate named by `doc-no-inline-32343` with 27 source lines and 9 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/32343.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`, `#[doc(no_inline)]`, `#[doc(no_inline)]`.
Public surface under test: `struct Foo`, `struct Bar`, `module bar`, `re-export foo::Foo' //@ !has - '//code/a' 'Foo' #[doc(no_inline)] pub use foo::Foo`, `re-export foo::Bar' //@ has - '//code/a' 'Bar' #[doc(no_inline)] pub use foo::Bar`, `re-export ::foo::Bar`.
Rustdoc-test directives: !has=3, has=6.
Representative checks: `//@ !has foobar/struct.Foo.html`; `//@ has foobar/index.html`; `//@ has - '//code' 'pub use foo::Foo'`; `//@ !has - '//code/a' 'Foo'`; `//@ !has foobar/struct.Bar.html`; `//@ has foobar/index.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `!has` 3, `has` 6.
Observed generated pages include: `foobar/struct.Foo.html`, `foobar/index.html`, `foobar/struct.Bar.html`, `foobar/bar/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
