# Research: sources/rust/tests/rustdoc-html/intra-doc/inherent-associated-types.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/inherent-associated-types.rs` is a small Rust crate or auxiliary crate named by `inherent-associated-types` with 46 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: [`Simple::Type`] / ///////////////////////////////////// / 'struct.Parametrized.html#associatedtype.Proj' / [`Parametrized<bool>::Proj`] / FIXME(inherent_associated_types): The intra-doc link below should point to `Proj-1` not `Proj`..

## Important APIs/Data Structures

Crate/item attributes: `#![feature(inherent_associated_types)]`, `#![allow(incomplete_features)]`, `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `struct Parametrized`, `enum Simple`, `type alias Type`, `type alias Test0`, `type alias Test1`, `type alias Proj`.
Implementation blocks under test: `impl Simple`, `impl Parametrized<bool>`, `impl Parametrized<i32>`.
Rustdoc-test directives: !has=1, has=5.
Representative checks: `//@ has inherent_associated_types/index.html`; `//@ has - '//a/@href' 'enum.Simple.html#associatedtype.Type'`; `//@ has 'inherent_associated_types/type.Test0.html' '//a/@href' \`; `//@ has 'inherent_associated_types/type.Test1.html'`; `//@ has - '//a/@href' 'struct.Parametrized.html#associatedtype.Proj'`; `//@ !has - '//a/@href' 'struct.Parametrized.html#associatedtype.Proj-1'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `inherent_associated_types`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `!has` 1, `has` 5.
Observed generated pages include: `inherent_associated_types/index.html`, `enum.Simple.html`, `inherent_associated_types/type.Test0.html`, `inherent_associated_types/type.Test1.html`, `struct.Parametrized.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
