# Research: sources/rust/tests/rustdoc-html/impl/doc_auto_cfg_nested_impl.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/impl/doc_auto_cfg_nested_impl.rs` is a small Rust crate or auxiliary crate named by `doc-auto-cfg-nested-impl` with 25 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for <https://github.com/rust-lang/rust/issues/101129>. / 'Available on non-crate feature coolstuff only.' / This impl should also have the `not(feature = "coolstuff")`. / 'Available on non-crate feature coolstuff only.'.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![crate_type = "lib"]`, `#![crate_name = "foo"]`, `#[cfg(not(feature = "coolstuff"))]`, `#[cfg(not(feature = "coolstuff"))]`.
Public surface under test: `struct S`, `trait MyTrait1`, `trait MyTrait2`.
Implementation blocks under test: `impl MyTrait1 for S`, `impl MyTrait2 for S`.
Rustdoc-test directives: has=3.
Representative checks: `//@ has foo/struct.S.html`; `//@ has - '//*[@id="impl-MyTrait1-for-S"]//*[@class="stab portability"]' \`; `//@ has - '//*[@id="impl-MyTrait2-for-S"]//*[@class="stab portability"]' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use crate::{S, MyTrait2}`
- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `has` 3.
Observed generated pages include: `foo/struct.S.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
