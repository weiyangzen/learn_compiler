# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-inherit-from-module-79201.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-inherit-from-module-79201.rs` is a small Rust crate or auxiliary crate named by `doc-cfg-inherit-from-module-79201` with 45 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/79201.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foo"]`, `#![feature(doc_cfg)]`, `#[doc(cfg(feature = "foo-root"))]`, `#[doc(cfg(feature = "foo-public-mod"))]`, `#[doc(cfg(feature = "foo-private-mod"))]`, `#[doc(cfg(feature = "foo-const"))]`, `#[doc(cfg(feature = "foo-fn"))]`, `#[doc(cfg(feature = "foo-method"))]`.
Public surface under test: `trait Foo`, `module public`.
Implementation blocks under test: `impl crate::Foo for usize`, `impl crate::Foo for u8`, `impl crate::Foo for u16`, `impl crate::Foo for u32`, `impl crate::Foo for u64`, `impl dyn Foo`, `impl crate::Foo for u128`.
Rustdoc-test directives: count=1, has=1, matches=5.
Representative checks: `//@ has 'foo/trait.Foo.html'`; `//@ count - '//*[@class="stab portability"]' 6`; `//@ matches - '//*[@class="stab portability"]' 'crate feature foo-root'`; `//@ matches - '//*[@class="stab portability"]' 'crate feature foo-public-mod'`; `//@ matches - '//*[@class="stab portability"]' 'crate feature foo-private-mod'`; `//@ matches - '//*[@class="stab portability"]' 'crate feature foo-fn'`.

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

Directive mix: `count` 1, `has` 1, `matches` 5.
Observed generated pages include: `foo/trait.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
