# Research: sources/rust/tests/rustdoc-html/intra-doc/assoc-reexport-super.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/assoc-reexport-super.rs` is a small Rust crate or auxiliary crate named by `assoc-reexport-super` with 21 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for #93205 / An alias for [`Self::FOO`]..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct MyNewType`, `constant FOO`, `constant FOO2`, `re-export generated::MyNewType`.
Implementation blocks under test: `impl MyNewType`, `impl super::MyNewType`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has 'foo/struct.MyNewType.html' '//a[@href="struct.MyNewType.html#associatedconstant.FOO"]' 'Self::FOO'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 1.
Observed generated pages include: `foo/struct.MyNewType.html`, `struct.MyNewType.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
