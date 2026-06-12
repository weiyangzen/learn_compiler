# Research: sources/rust/tests/rustdoc-html/intra-doc/adt-through-alias.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/adt-through-alias.rs` is a small Rust crate or auxiliary crate named by `adt-through-alias` with 72 source lines and 12 rustdoc test directives.

Source comments/doc comments identify the local concern as: [`TheStructAlias::the_field`] / [`TheEnumAlias::TheVariant`] / [`TheEnumAlias::TheVariant::the_field`] / [`TheUnionAlias::f1`] / [`TheStruct::trait_`].

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function inherent`, `struct TheStruct`, `enum TheEnum`, `trait Trait`, `union TheUnion`, `type alias TheStructAlias`, `type alias TheEnumAlias`, `type alias TheUnionAlias`.
Implementation blocks under test: `impl Trait for TheStruct`, `impl Trait for TheEnumAlias`, `impl TheStruct`, `impl TheEnumAlias`.
Rustdoc-test directives: has=12.
Representative checks: `//@ has foo/index.html '//a[@href="type.TheStructAlias.html#structfield.the_field"]' 'TheStructAlias::the_field'`; `//@ has foo/index.html '//a[@href="type.TheEnumAlias.html#variant.TheVariant"]' 'TheEnumAlias::TheVariant'`; `//@ has foo/index.html '//a[@href="type.TheEnumAlias.html#variant.TheVariant.field.the_field"]' 'TheEnumAlias::TheVariant::the_field'`; `//@ has foo/index.html '//a[@href="type.TheUnionAlias.html#structfield.f1"]' 'TheUnionAlias::f1'`; `//@ has foo/index.html '//a[@href="struct.TheStruct.html#method.trait_"]' 'TheStruct::trait_'`; `//@ has foo/index.html '//a[@href="struct.TheStruct.html#method.trait_"]' 'TheStructAlias::trait_'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

A `main` function is present for executable/doctest scenarios, but in rustdoc-html mode the key observable is still the produced documentation or doctest harness behavior.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 12.
Observed generated pages include: `foo/index.html`, `type.TheStructAlias.html`, `type.TheEnumAlias.html`, `type.TheUnionAlias.html`, `struct.TheStruct.html`, `enum.TheEnum.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
