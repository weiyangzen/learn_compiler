# Research: sources/rust/tests/rustdoc-html/intra-doc/basic.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/basic.rs` is a small Rust crate or auxiliary crate named by `basic` with 112 source lines and 44 rustdoc test directives.

Source comments/doc comments identify the local concern as: In this crate we would like to link to: / * [`ThisType`](ThisType) / * [`ThisType::this_method`](ThisType::this_method) / * [`ThisType::this_assoc_fn`](ThisType::this_assoc_fn) / * [`ThisEnum`](ThisEnum).

## Important APIs/Data Structures

Crate/item attributes: `#![allow(rustdoc::redundant_explicit_links)]`, `#[macro_export]`, `#[allow(nonstandard_style)]`.
Public surface under test: `function this_assoc_fn`, `function this_method`, `function this_function`, `function SoAmbiguous`, `struct ThisType`, `struct SomeOtherType`, `enum ThisEnum`, `trait ThisTrait`, `trait SoAmbiguous`, `union ThisUnion`, `type alias ThisAlias`, `constant THIS_CONST`, `static THIS_STATIC`, `macro this_macro`.
Implementation blocks under test: `impl ThisType`.
Rustdoc-test directives: has=44.
Representative checks: `//@ has basic/index.html`; `//@ has - '//a/@href' 'struct.ThisType.html'`; `//@ has - '//a/@title' 'struct basic::ThisType'`; `//@ has - '//a/@href' 'struct.ThisType.html#method.this_method'`; `//@ has - '//a/@title' 'method basic::ThisType::this_method'`; `//@ has - '//a/@href' 'struct.ThisType.html#method.this_assoc_fn'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 44.
Observed generated pages include: `basic/index.html`, `struct.ThisType.html`, `enum.ThisEnum.html`, `trait.ThisTrait.html`, `type.ThisAlias.html`, `union.ThisUnion.html`, `fn.this_function.html`, `constant.THIS_CONST.html`, `static.THIS_STATIC.html`, `macro.this_macro.html`, `trait.SoAmbiguous.html`, `fn.SoAmbiguous.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
