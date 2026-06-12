# Research: sources/rust/tests/rustdoc-html/doc-cfg/duplicate-cfg.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/duplicate-cfg.rs` is a small Rust crate or auxiliary crate named by `duplicate-cfg` with 54 source lines and 21 rustdoc test directives.

Source comments/doc comments identify the local concern as: my feature sync struct.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(doc_cfg)]`, `#[doc(cfg(feature = "sync"))]`, `#[doc(cfg(feature = "sync"))]`, `#[doc(cfg(feature = "sync"))]`, `#[doc(cfg(feature = "sync"))]`, `#[doc(cfg(all(feature = "sync", feature = "send")))]`, `#[doc(cfg(feature = "sync"))]`, `#[doc(cfg(feature = "sync"))]`, `#[doc(cfg(all(feature = "sync", feature = "send")))]`, ... .
Public surface under test: `struct Foo`, `struct Bar`, `struct Baz`, `struct Qux`, `struct Quux`, `module bar`, `module baz`, `module qux`, `module quux`.
Rustdoc-test directives: has=20, matches=1.
Representative checks: `//@ has 'foo/index.html'`; `//@ matches '-' '//dt//*[@class="stab portability"]' '^sync$'`; `//@ has '-' '//dt//*[@class="stab portability"]/@title' 'Available on crate feature `sync` only'`; `//@ has 'foo/struct.Foo.html'`; `//@ has '-' '//*[@class="stab portability"]' 'sync'`; `//@ has 'foo/bar/index.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `has` 20, `matches` 1.
Observed generated pages include: `foo/index.html`, `foo/struct.Foo.html`, `foo/bar/index.html`, `foo/bar/struct.Bar.html`, `foo/baz/index.html`, `foo/baz/struct.Baz.html`, `foo/qux/index.html`, `foo/qux/struct.Qux.html`, `foo/quux/index.html`, `foo/quux/struct.Quux.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
