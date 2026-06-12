# Research: sources/rust/tests/rustdoc-html/doc-cfg/trait-impls-manual.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/trait-impls-manual.rs` is a small Rust crate or auxiliary crate named by `trait-impls-manual` with 93 source lines and 23 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that `doc_cfg` feature is working as expected on trait impls. / Regression test for <https://github.com/rust-lang/rust/issues/153655>. / If you need to update this XPath, in particular `item-info`, update all / the others in this file. / We use this to force xpath tests to be updated if `item-info` class is changed..

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![doc(auto_cfg(hide(`, `#![crate_name = "foo"]`, `#[doc(cfg(any(target_pointer_width = "64", target_arch = "wasm32")))]`, `#[doc(auto_cfg(hide(target_arch = "wasm32")))]`, `#[doc(cfg(any(target_pointer_width = "64", target_arch = "wasm32")))]`, `#[doc(auto_cfg = false)]`, `#[doc(cfg(any(target_pointer_width = "64", target_arch = "wasm32")))]`, `#[doc(cfg(any(target_pointer_width = "64", target_arch = "wasm32")))]`, `#[doc(auto_cfg(hide(target_arch = "wasm32")))]`, ... .
Public surface under test: `function plain_auto`, `struct X`, `struct Y`, `struct Z`, `struct W`, `trait Trait`, `trait Bob`, `trait Foo`.
Implementation blocks under test: `impl super::Trait for super::X`, `impl super::Bob for super::X`, `impl super::Foo for super::X`, `impl super::Y`, `impl super::Z`, `impl super::W`.
Rustdoc-test directives: count=16, has=7.
Representative checks: `//@ has 'foo/struct.X.html'`; `//@ count - '//*[@id="impl-Bob-for-X"]' 1`; `//@ count - '//*[@id="impl-Bob-for-X"]/*[@class="item-info"]' 0`; `//@ count - '//*[@id="impl-Trait-for-X"]' 1`; `//@ count - '//*[@id="impl-Trait-for-X"]/*[@class="item-info"]' 0`; `//@ count - '//*[@id="impl-Foo-for-X"]/*[@class="item-info"]' 1`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `count` 16, `has` 7.
Observed generated pages include: `foo/struct.X.html`, `foo/trait.Trait.html`, `foo/trait.Bob.html`, `foo/trait.Foo.html`, `foo/struct.Y.html`, `foo/struct.Z.html`, `foo/struct.W.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
