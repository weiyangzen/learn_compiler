# Research: sources/rust/tests/rustdoc-html/duplicate_impls/sidebar-links-duplicate-impls-33054.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/duplicate_impls/sidebar-links-duplicate-impls-33054.rs` is a small Rust crate or auxiliary crate named by `sidebar-links-duplicate-impls-33054` with 17 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: ignore-tidy-linelength / https://github.com/rust-lang/rust/issues/100679.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foo"]`, `#[doc(inline)]`.
Public surface under test: `module impls`, `re-export impls as impls2`.
Rustdoc-test directives: count=3, has=5.
Representative checks: `//@ has foo/impls/struct.Foo.html`; `//@ has - '//h3[@class="code-header"]' 'impl Foo'`; `//@ has - '//h3[@class="code-header"]' 'impl Bar for Foo'`; `//@ count - '//*[@id="trait-implementations-list"]//*[@class="impl"]' 1`; `//@ count - '//*[@id="main-content"]/div[@id="implementations-list"]/details/summary/*[@class="impl"]' 1`; `//@ has foo/impls/bar/trait.Bar.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `count` 3, `has` 5.
Observed generated pages include: `foo/impls/struct.Foo.html`, `foo/impls/bar/trait.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
