# Research: sources/rust/tests/rustdoc-html/doc-cfg/extern-items.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/extern-items.rs` is a small Rust crate or auxiliary crate named by `extern-items` with 27 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: Ensure that the `cfg` on the extern blocks are correctly taken into account by / their children. / Regression test for <https://github.com/rust-lang/rust/issues/150268>..

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![crate_name = "foo"]`, `#[cfg(not(feature = "banana"))]`, `#[cfg(not(feature = "banana"))]`.
Public surface under test: `function doc_cfg_works`, `function doc_cfg_doesnt_work`.
Rustdoc-test directives: count=1, has=6.
Representative checks: `//@ has 'foo/index.html'`; `//@ count - '//*[@class="stab portability"]' 2`; `//@ has - '//*[@class="stab portability"]' 'Non-banana'`; `//@ has 'foo/fn.doc_cfg_doesnt_work.html'`; `//@ has - '//*[@class="stab portability"]' 'Available on non-crate feature banana only.'`; `//@ has 'foo/fn.doc_cfg_works.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `count` 1, `has` 6.
Observed generated pages include: `foo/index.html`, `foo/fn.doc_cfg_doesnt_work.html`, `foo/fn.doc_cfg_works.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
