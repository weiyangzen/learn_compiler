# Research: sources/rust/tests/rustdoc-html/impl/impl-trait-precise-capturing.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-trait-precise-capturing.rs` is a small Rust crate or auxiliary crate named by `impl-trait-precise-capturing` with 27 source lines and 8 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function two`, `function params`, `function none`, `function first`, `re-export precise_capturing::cross_crate_empty`, `re-export precise_capturing::cross_crate_missing`, `re-export precise_capturing::cross_crate_args`.
Rustdoc-test directives: aux-build:precise-capturing.rs=1, has=6, matches=1.
Representative checks: `//@ aux-build:precise-capturing.rs`; `//@ has foo/fn.two.html '//section[@id="main-content"]//pre' "-> impl Sized + use<'b, 'a>"`; `//@ has foo/fn.params.html '//section[@id="main-content"]//pre' "-> impl Sized + use<'a, T, N>"`; `//@ has foo/fn.none.html '//section[@id="main-content"]//pre' "-> impl Sized + use<>"`; `//@ has foo/fn.first.html '//section[@id="main-content"]//pre' "-> impl use<> + Sized"`; `//@ has foo/fn.cross_crate_empty.html '//section[@id="main-content"]//pre' "-> impl Sized + use<>"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:precise-capturing.rs`
- `extern crate precise_capturing`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `aux-build:precise-capturing.rs` 1, `has` 6, `matches` 1.
Observed generated pages include: `foo/fn.two.html`, `foo/fn.params.html`, `foo/fn.none.html`, `foo/fn.first.html`, `foo/fn.cross_crate_empty.html`, `foo/fn.cross_crate_missing.html`, `foo/fn.cross_crate_args.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
