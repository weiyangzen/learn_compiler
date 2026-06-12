# Research: sources/rust/tests/rustdoc-html/intra-doc/extern-reference-link.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/extern-reference-link.rs` is a small Rust crate or auxiliary crate named by `extern-reference-link` with 8 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: [SomeStruct] / [SomeStruct]: pub_struct::SomeStruct.

## Important APIs/Data Structures

Public surface under test: `function foo`.
Rustdoc-test directives: aux-build:pub-struct.rs=1, compile-flags:=1.
Representative checks: `//@ compile-flags: --extern pub_struct`; `//@ aux-build:pub-struct.rs`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ compile-flags: --extern pub_struct`
- `//@ aux-build:pub-struct.rs`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:pub-struct.rs` 1, `compile-flags:` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
