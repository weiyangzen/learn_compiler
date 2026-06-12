# Research: sources/rust/tests/rustdoc-html/intra-doc/generic-params.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/generic-params.rs` is a small Rust crate or auxiliary crate named by `generic-params` with 64 source lines and 20 rustdoc test directives.

Source comments/doc comments identify the local concern as: ignore-tidy-linelength / Here's a link to [`Vec<T>`] and one to [`Box<Vec<Option<T>>>`]. / Here's a link to [`Iterator<Box<T>>::Item`]. / And what about a link to [just `Option`](Option) and, [with the generic, `Option<T>`](Option<T>)? / We should also try linking to [`Result<T, E>`]; it has *two* generics!.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![allow(rustdoc::redundant_explicit_links)]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: has=20.
Representative checks: `//@ has foo/index.html '//a[@href="{{channel}}/alloc/vec/struct.Vec.html"]' 'Vec<T>'`; `//@ has foo/index.html '//a[@href="{{channel}}/alloc/boxed/struct.Box.html"]' 'Box<Vec<Option<T>>>'`; `//@ has foo/index.html '//a[@href="{{channel}}/core/iter/traits/iterator/trait.Iterator.html#associatedtype.Item"]' 'Iterator<Box<T>>::Item'`; `//@ has foo/index.html '//a[@href="{{channel}}/core/option/enum.Option.html"]' 'just Option'`; `//@ has foo/index.html '//a[@href="{{channel}}/core/option/enum.Option.html"]' 'with the generic, Option<T>'`; `//@ has foo/index.html '//a[@href="{{channel}}/core/result/enum.Result.html"]' 'Result<T, E>'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `use std::any::TypeId`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 20.
Observed generated pages include: `foo/index.html`, `/alloc/vec/struct.Vec.html`, `/alloc/boxed/struct.Box.html`, `/core/iter/traits/iterator/trait.Iterator.html`, `/core/option/enum.Option.html`, `/core/result/enum.Result.html`, `/core/any/struct.TypeId.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
