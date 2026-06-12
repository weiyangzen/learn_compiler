# Research: sources/rust/tests/rustdoc-html/doc_auto_cfg.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc_auto_cfg.rs` is a small Rust crate or auxiliary crate named by `doc-auto-cfg` with 78 source lines and 20 rustdoc test directives.

Source comments/doc comments identify the local concern as: Basic tests covering RFC 3631 features. / Should not have `moustache` listed. / Should re-enable `auto_cfg` and make `moustache` listed. / 'Available on non-crate feature moustache only.' / Should re-enable `auto_cfg` and make `moustache` listed for itself.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(doc_cfg)]`, `#![doc(auto_cfg(hide(feature = "hidden")))]`, `#[cfg(not(feature = "hidden"))]`, `#[doc(auto_cfg(show(feature = "hidden")))]`, `#[doc(auto_cfg(hide(feature = "hidden")))]`, `#[doc(auto_cfg(show(feature = "hidden")))]`, `#[cfg(not(feature = "moustache"))]`, `#[doc(auto_cfg = false)]`, `#[doc(auto_cfg)]`, ... .
Public surface under test: `struct A`, `struct B`, `struct X`, `struct Y`, `struct Z`, `module m`, `module inner`, `module n`, `module o`.
Rustdoc-test directives: !has=1, count=7, has=12.
Representative checks: `//@ has 'foo/index.html'`; `//@ !has - '//*[@class="stab portability"]' 'Non-moustache'`; `//@ has - '//*[@class="stab portability"]' 'Non-pistache'`; `//@ count - '//*[@class="stab portability"]' 1`; `//@ has 'foo/m/index.html'`; `//@ count - '//*[@title="Available on non-crate feature `hidden` only"]' 2`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `!has` 1, `count` 7, `has` 12.
Observed generated pages include: `foo/index.html`, `foo/m/index.html`, `foo/m/struct.A.html`, `foo/m/inner/index.html`, `foo/m/inner/struct.B.html`, `foo/m/inner/struct.A.html`, `foo/m/struct.B.html`, `foo/n/index.html`, `foo/n/struct.X.html`, `foo/n/struct.Y.html`, `foo/n/inner/index.html`, `foo/n/inner/struct.Y.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
