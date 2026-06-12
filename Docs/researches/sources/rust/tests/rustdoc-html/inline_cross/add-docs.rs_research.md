# Research: sources/rust/tests/rustdoc-html/inline_cross/add-docs.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/add-docs.rs` is a small Rust crate or auxiliary crate named by `add-docs` with 10 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: Doc comment from 'pub use',.

## Important APIs/Data Structures

Public surface under test: `re-export inner::MyStruct`.
Rustdoc-test directives: aux-build:add-docs.rs=1, has=1, hasraw=1.
Representative checks: `//@ aux-build:add-docs.rs`; `//@ has add_docs/struct.MyStruct.html`; `//@ hasraw add_docs/struct.MyStruct.html "Doc comment from ‘pub use’, Doc comment from definition"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:add-docs.rs`
- `extern crate inner`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:add-docs.rs` 1, `has` 1, `hasraw` 1.
Observed generated pages include: `add_docs/struct.MyStruct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
