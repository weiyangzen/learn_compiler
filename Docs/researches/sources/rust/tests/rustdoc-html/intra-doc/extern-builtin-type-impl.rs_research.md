# Research: sources/rust/tests/rustdoc-html/intra-doc/extern-builtin-type-impl.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/extern-builtin-type-impl.rs` is a small Rust crate or auxiliary crate named by `extern-builtin-type-impl` with 12 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: Reexport of a structure that derefs to a type with lang item impls having doc links in their / comments. The doc link points to an associated item, so we check that traits in scope for that / link are populated..

## Important APIs/Data Structures

Crate/item attributes: `#![no_std]`.
Public surface under test: `re-export extern_builtin_type_impl_dep::DerefsToF64`.
Rustdoc-test directives: aux-build:extern-builtin-type-impl-dep.rs=1.
Representative checks: `//@ aux-build:extern-builtin-type-impl-dep.rs`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:extern-builtin-type-impl-dep.rs`
- `extern crate extern_builtin_type_impl_dep`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:extern-builtin-type-impl-dep.rs` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
