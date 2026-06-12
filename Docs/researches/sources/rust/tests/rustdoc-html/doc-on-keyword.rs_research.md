# Research: sources/rust/tests/rustdoc-html/doc-on-keyword.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-on-keyword.rs` is a small Rust crate or auxiliary crate named by `doc-on-keyword` with 14 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: While working on <https://github.com/rust-lang/rust/pull/149645>, the / intra doc links on keyword/attribute items were not processed. / [`Send`] and [Sync].

## Important APIs/Data Structures

Crate/item attributes: `#![feature(rustdoc_internals)]`, `#![crate_name = "foo"]`, `#[doc(keyword = "trait")]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: has=3.
Representative checks: `//@ has 'foo/keyword.trait.html'`; `//@ has - '//a[@href="{{channel}}/core/marker/trait.Send.html"]' 'Send'`; `//@ has - '//a[@href="{{channel}}/core/marker/trait.Sync.html"]' 'Sync'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- unstable feature gate `rustdoc_internals`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 3.
Observed generated pages include: `foo/keyword.trait.html`, `/core/marker/trait.Send.html`, `/core/marker/trait.Sync.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
