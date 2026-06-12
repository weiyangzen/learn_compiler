# Research: sources/rust/tests/rustdoc-html/doc-cfg/impl-foreign-type.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/impl-foreign-type.rs` is a small Rust crate or auxiliary crate named by `impl-foreign-type` with 16 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that the `doc_cfg` feature works on foreign types impl. / Regression test for <https://github.com/rust-lang/rust/issues/150268>. / ignore-tidy-linelength.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![crate_name = "foo"]`, `#[cfg(not(feature = "alloc"))]`.
Public surface under test: `trait Blob`.
Implementation blocks under test: `impl Blob for std::boxed::Box<R>`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has 'foo/trait.Blob.html'`; `//@ has - '//*[@id="impl-Blob-for-Box%3CR%3E"]//*[@class="stab portability"]' 'Available on non-crate feature alloc only.'`.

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

Directive mix: `has` 2.
Observed generated pages include: `foo/trait.Blob.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
