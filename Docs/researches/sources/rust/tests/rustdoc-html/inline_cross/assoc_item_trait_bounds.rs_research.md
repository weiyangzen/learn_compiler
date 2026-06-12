# Research: sources/rust/tests/rustdoc-html/inline_cross/assoc_item_trait_bounds.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/assoc_item_trait_bounds.rs` is a small Rust crate or auxiliary crate named by `assoc-item-trait-bounds` with 58 source lines and 28 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for issues #77763, #84579 and #102142. / Check that we don't render any where-clauses for the following associated types since / all corresponding projection equality predicates should have already been re-sugared / to associated type bindings: / "fn make<F>(_: F, _: impl FnMut(&str) -> bool)\.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "main"]`.
Public surface under test: `re-export aux::Main`, `re-export aux::Aid`, `re-export aux::Implementor`.
Rustdoc-test directives: aux-build:assoc_item_trait_bounds.rs=1, build-aux-docs=1, has=22, ignore-cross-compile=1, snapshot=3.
Representative checks: `//@ aux-build:assoc_item_trait_bounds.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has main/trait.Main.html`; `//@ has - '//*[@id="associatedtype.Out0"]' 'type Out0: Support<Item = ()>'`; `//@ has - '//*[@id="associatedtype.Out1"]' 'type Out1: Support<Item = Self::Item>'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:assoc_item_trait_bounds.rs`
- `//@ ignore-cross-compile`
- `extern crate assoc_item_trait_bounds`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:assoc_item_trait_bounds.rs` 1, `build-aux-docs` 1, `has` 22, `ignore-cross-compile` 1, `snapshot` 3.
Observed generated pages include: `main/trait.Main.html`, `main/trait.Aid.html`, `main/struct.Implementor.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
