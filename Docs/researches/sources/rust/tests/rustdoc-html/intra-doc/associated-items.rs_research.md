# Research: sources/rust/tests/rustdoc-html/intra-doc/associated-items.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/associated-items.rs` is a small Rust crate or auxiliary crate named by `associated-items` with 70 source lines and 9 rustdoc test directives.

Source comments/doc comments identify the local concern as: [`std::collections::BTreeMap::into_iter`] / [`String::from`] is ambiguous as to which `From` impl / [Vec::into_iter()] uses a disambiguator / Link to [MyStruct], [link from struct][MyStruct::method], [MyStruct::clone], [MyStruct::Input] / [link from method][MyStruct::method] on method.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `function foo`, `struct MyStruct`, `struct S`, `enum MyEnum`, `trait T`, `trait T1`, `trait T2`, `type alias MyEnumAlias`.
Implementation blocks under test: `impl Clone for MyStruct`, `impl T for MyStruct`, `impl T1 for S`, `impl T2 for S`.
Rustdoc-test directives: has=9.
Representative checks: `//@ has 'associated_items/fn.foo.html' '//a[@href="{{channel}}/alloc/collections/btree/map/struct.BTreeMap.html#method.into_iter"]' 'std::collections::BTreeMap::into_iter'`; `//@ has 'associated_items/fn.foo.html' '//a[@href="{{channel}}/alloc/string/struct.String.html#method.from"]' 'String::from'`; `//@ has 'associated_items/fn.foo.html' '//a[@href="{{channel}}/alloc/vec/struct.Vec.html#method.into_iter"]' 'Vec::into_iter'`; `//@ has 'associated_items/struct.MyStruct.html' '//a[@href="struct.MyStruct.html"]' 'MyStruct'`; `//@ has 'associated_items/struct.MyStruct.html' '//a[@href="struct.MyStruct.html#method.method"]' 'link from struct'`; `//@ has 'associated_items/struct.MyStruct.html' '//a[@href="struct.MyStruct.html#method.clone"]' 'MyStruct::clone'`.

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

Directive mix: `has` 9.
Observed generated pages include: `associated_items/fn.foo.html`, `/alloc/collections/btree/map/struct.BTreeMap.html`, `/alloc/string/struct.String.html`, `/alloc/vec/struct.Vec.html`, `associated_items/struct.MyStruct.html`, `struct.MyStruct.html`, `associated_items/enum.MyEnum.html`, `type.MyEnumAlias.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
