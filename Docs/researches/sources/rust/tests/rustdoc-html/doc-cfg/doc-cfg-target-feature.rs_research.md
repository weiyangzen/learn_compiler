# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-target-feature.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-target-feature.rs` is a small Rust crate or auxiliary crate named by `doc-cfg-target-feature` with 21 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: #49723: rustdoc didn't add target features when extracting or running doctests / # Examples / #![feature(cfg_target_feature)] / #[cfg(target_feature = "sse")] / assert!(false);.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#[doc(cfg(target_feature = "sse"))]`.
Public surface under test: `function foo`.
Rustdoc-test directives: compile-flags:--test=1, only-x86_64=1, should-fail=1.
Representative checks: `//@ only-x86_64`; `//@ compile-flags:--test`; `//@ should-fail`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ compile-flags:--test`
- unstable feature gate `doc_cfg`
- unstable feature gate `cfg_target_feature`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `compile-flags:--test` 1, `only-x86_64` 1, `should-fail` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
