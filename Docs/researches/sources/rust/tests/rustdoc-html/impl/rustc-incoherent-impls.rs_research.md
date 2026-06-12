# Research: sources/rust/tests/rustdoc-html/impl/rustc-incoherent-impls.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/rustc-incoherent-impls.rs` is a small Rust crate or auxiliary crate named by `rustc-incoherent-impls` with 29 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: The only way this actually shows up is if the type gets inlined..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(rustc_attrs)]`, `#[doc(inline)]`, `#[rustc_allow_incoherent_impl]`, `#[doc(inline)]`, `#[rustc_allow_incoherent_impl]`.
Public surface under test: `function do_something`, `re-export incoherent_impl_types::FooTrait`, `re-export incoherent_impl_types::FooStruct`.
Implementation blocks under test: `impl dyn FooTrait`, `impl FooStruct`.
Rustdoc-test directives: aux-build:incoherent-impl-types.rs=1, build-aux-docs=1, count=2, has=2.
Representative checks: `//@ aux-build:incoherent-impl-types.rs`; `//@ build-aux-docs`; `//@ has foo/trait.FooTrait.html`; `//@ count - '//section[@id="method.do_something"]' 1`; `//@ has foo/struct.FooStruct.html`; `//@ count - '//section[@id="method.do_something"]' 1`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:incoherent-impl-types.rs`
- `extern crate incoherent_impl_types`
- unstable feature gate `rustc_attrs`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `aux-build:incoherent-impl-types.rs` 1, `build-aux-docs` 1, `count` 2, `has` 2.
Observed generated pages include: `foo/trait.FooTrait.html`, `foo/struct.FooStruct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
