# Research: sources/rust/tests/rustdoc-html/feature-gate-doc_auto_cfg.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/feature-gate-doc_auto_cfg.rs` is a small Rust crate or auxiliary crate named by `feature-gate-doc-auto-cfg` with 9 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![crate_name = "foo"]`, `#[cfg(not(test))]`.
Public surface under test: `function foo`.
Rustdoc-test directives: count=1, has=1.
Representative checks: `//@ has foo/fn.foo.html`; `//@ count - '//*[@class="item-info"]/*[@class="stab portability"]' 0`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `count` 1, `has` 1.
Observed generated pages include: `foo/fn.foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
