# Research: sources/rust/tests/rustdoc-html/doc-cfg/reexports.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/reexports.rs` is a small Rust crate or auxiliary crate named by `reexports` with 35 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that reexports cfgs are correctly computed. / Regression test for <https://github.com/rust-lang/rust/issues/150268>. / ignore-tidy-linelength / Depends on `banana` feature. / Also depends on `banana` feature..

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![crate_name = "foo"]`, `#[cfg(not(feature = "yoyo"))]`, `#[cfg(not(feature = "banana"))]`, `#[cfg(not(feature = "ananas"))]`.
Public surface under test: `struct FlatBanana`, `struct SubBanana`, `re-export self::banana::*`, `re-export self::banana::SubBanana as Yolo`, `re-export self::sub_banana::*`.
Rustdoc-test directives: has=6.
Representative checks: `//@ has 'foo/struct.FlatBanana.html'`; `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'Available on non-crate feature banana and non-crate feature yoyo only.'`; `//@ has 'foo/struct.SubBanana.html'`; `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'Available on non-crate feature ananas and non-crate feature banana and non-crate feature yoyo only.'`; `//@ has 'foo/struct.Yolo.html'`; `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'Available on non-crate feature ananas and non-crate feature banana only.'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `has` 6.
Observed generated pages include: `foo/struct.FlatBanana.html`, `foo/struct.SubBanana.html`, `foo/struct.Yolo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
