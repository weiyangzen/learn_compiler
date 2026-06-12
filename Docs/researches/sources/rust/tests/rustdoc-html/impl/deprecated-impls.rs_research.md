# Research: sources/rust/tests/rustdoc-html/impl/deprecated-impls.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/deprecated-impls.rs` is a small Rust crate or auxiliary crate named by `deprecated-impls` with 119 source lines and 35 rustdoc test directives.

Source comments/doc comments identify the local concern as: fn_with_doc short / fn_with_doc full / fn_empty_with_doc short / fn_empty_with_doc full / fn_def_with_doc short.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[deprecated(since = "1.0.1", note = "fn_with_doc")]`, `#[deprecated(since = "1.0.2", note = "fn_without_doc")]`, `#[deprecated(since = "1.0.3", note = "fn_empty_with_doc")]`, `#[deprecated(since = "1.0.4", note = "fn_empty_without_doc")]`, `#[deprecated(since = "1.0.5", note = "fn_def_with_doc")]`, `#[deprecated(since = "1.0.6", note = "fn_def_without_doc")]`, `#[deprecated(since = "1.0.7", note = "fn_def_def_with_doc")]`, `#[deprecated(since = "1.0.8", note = "fn_def_def_without_doc")]`.
Public surface under test: `function fn_with_doc`, `function fn_without_doc`, `struct Foo0`, `struct Foo1`, `struct Foo2`, `trait Bar`.
Implementation blocks under test: `impl Foo0`, `impl Bar for Foo1`, `impl Bar for Foo2`.
Rustdoc-test directives: !hasraw=4, has=17, hasraw=14.
Representative checks: `//@ has foo/struct.Foo0.html`; `//@ has - '//*[@class="stab deprecated"]' 'Deprecated since 1.0.1: fn_with_doc'`; `//@ hasraw - 'fn_with_doc short'`; `//@ hasraw - 'fn_with_doc full'`; `//@ has - '//*[@class="stab deprecated"]' 'Deprecated since 1.0.2: fn_without_doc'`; `//@ has foo/struct.Foo1.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `!hasraw` 4, `has` 17, `hasraw` 14.
Observed generated pages include: `foo/struct.Foo0.html`, `foo/struct.Foo1.html`, `foo/struct.Foo2.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
