# Research: sources/rust/tests/rustdoc-html/impl/implementors-unstable-75588.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/implementors-unstable-75588.rs` is a small Rust crate or auxiliary crate named by `implementors-unstable-75588` with 19 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: Ensure unstably exported traits have their Implementors sections. / https://github.com/rust-lang/rust/issues/75588 / issue #74672.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(extremely_unstable_foo)]`.
Public surface under test: `re-export realcore::Deref`, `re-export realcore::Join`.
Rustdoc-test directives: !has=1, aux-build:real_gimli.rs=1, aux-build:realcore.rs=1, has=1.
Representative checks: `//@ aux-build:realcore.rs`; `//@ aux-build:real_gimli.rs`; `//@ !has foo/trait.Deref.html '//*[@id="impl-Deref-for-EndianSlice"]//h3[@class="code-header"]' 'impl Deref for EndianSlice'`; `//@ has foo/trait.Join.html '//*[@id="impl-Join-for-Foo"]//h3[@class="code-header"]' 'impl Join for Foo'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:realcore.rs`
- `//@ aux-build:real_gimli.rs`
- `extern crate realcore`
- `extern crate real_gimli`
- unstable feature gate `extremely_unstable_foo`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `!has` 1, `aux-build:real_gimli.rs` 1, `aux-build:realcore.rs` 1, `has` 1.
Observed generated pages include: `foo/trait.Deref.html`, `foo/trait.Join.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
