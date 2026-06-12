# Research: sources/rust/tests/rustdoc-html/inline_cross/trait-vis.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/trait-vis.rs` is a small Rust crate or auxiliary crate named by `trait-vis` with 8 source lines and 3 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `re-export inner::SomeStruct`.
Rustdoc-test directives: aux-build:trait-vis.rs=1, has=2.
Representative checks: `//@ aux-build:trait-vis.rs`; `//@ has trait_vis/struct.SomeStruct.html`; `//@ has - '//h3[@class="code-header"]' 'impl Clone for SomeStruct'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:trait-vis.rs`
- `extern crate inner`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:trait-vis.rs` 1, `has` 2.
Observed generated pages include: `trait_vis/struct.SomeStruct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
