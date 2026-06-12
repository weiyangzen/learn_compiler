# Research: sources/rust/tests/rustdoc-html/inline_local/trait-vis.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/trait-vis.rs` is a small Rust crate or auxiliary crate named by `trait-vis` with 19 source lines and 3 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `struct SomeStruct`, `trait ThisTrait`, `re-export asdf::SomeStruct`.
Implementation blocks under test: `impl ThisTrait for SomeStruct`, `impl PrivateTrait for SomeStruct`.
Rustdoc-test directives: !has=1, has=2.
Representative checks: `//@ has trait_vis/struct.SomeStruct.html`; `//@ has - '//h3[@class="code-header"]' 'impl ThisTrait for SomeStruct'`; `//@ !has - '//h3[@class="code-header"]' 'impl PrivateTrait for SomeStruct'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use ThisTrait`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `!has` 1, `has` 2.
Observed generated pages include: `trait_vis/struct.SomeStruct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
