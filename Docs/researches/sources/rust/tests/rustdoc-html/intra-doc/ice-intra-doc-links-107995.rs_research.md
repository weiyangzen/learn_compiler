# Research: sources/rust/tests/rustdoc-html/intra-doc/ice-intra-doc-links-107995.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/ice-intra-doc-links-107995.rs` is a small Rust crate or auxiliary crate named by `ice-intra-doc-links-107995` with 29 source lines and 9 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for <https://github.com/rust-lang/rust/issues/107995>. / A foo, see also [ bar`] / [ `Path`] / [ Path`].

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc = "line ["]`, `#[doc = "Path"]`, `#[doc = "] line"]`.
Public surface under test: `function foo`, `function bar`, `function another`, `function last`, `struct Path`.
Rustdoc-test directives: has=9.
Representative checks: `//@ has 'foo/fn.foo.html'`; `//@ has - '//*[@class="docblock"]//a[@href="fn.bar.html"]' 'bar`'`; `//@ has 'foo/fn.bar.html'`; `//@ has - '//*[@class="docblock"]' 'line Path line'`; `//@ has - '//*[@class="docblock"]//a[@href="struct.Path.html"]' 'Path'`; `//@ has 'foo/fn.another.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 9.
Observed generated pages include: `foo/fn.foo.html`, `fn.bar.html`, `foo/fn.bar.html`, `struct.Path.html`, `foo/fn.another.html`, `foo/fn.last.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
