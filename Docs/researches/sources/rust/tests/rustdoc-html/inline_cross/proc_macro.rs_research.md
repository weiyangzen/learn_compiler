# Research: sources/rust/tests/rustdoc-html/inline_cross/proc_macro.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/proc_macro.rs` is a small Rust crate or auxiliary crate named by `proc-macro` with 37 source lines and 21 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `re-export some_macros::some_proc_macro`, `re-export some_macros::reexported_macro`, `re-export some_macros::some_proc_attr`, `re-export some_macros::SomeDerive`, `re-export some_macros::first_attr`, `re-export some_macros::second_attr`.
Rustdoc-test directives: aux-build:proc_macro.rs=1, build-aux-docs=1, has=13, hasraw=6.
Representative checks: `//@ aux-build:proc_macro.rs`; `//@ build-aux-docs`; `//@ has proc_macro/index.html`; `//@ has - '//a/@href' 'macro.some_proc_macro.html'`; `//@ has - '//a/@href' 'attr.some_proc_attr.html'`; `//@ has - '//a/@href' 'derive.SomeDerive.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:proc_macro.rs`
- `extern crate some_macros`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:proc_macro.rs` 1, `build-aux-docs` 1, `has` 13, `hasraw` 6.
Observed generated pages include: `proc_macro/index.html`, `macro.some_proc_macro.html`, `attr.some_proc_attr.html`, `derive.SomeDerive.html`, `proc_macro/macro.some_proc_macro.html`, `proc_macro/attr.some_proc_attr.html`, `proc_macro/derive.SomeDerive.html`, `proc_macro/macro.reexported_macro.html`, `proc_macro/attr.first_attr.html`, `proc_macro/attr.second_attr.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
