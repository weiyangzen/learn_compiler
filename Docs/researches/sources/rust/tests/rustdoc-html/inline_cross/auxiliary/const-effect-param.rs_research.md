# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/const-effect-param.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/const-effect-param.rs` is a small Rust crate or auxiliary crate named by `const-effect-param` with 17 source lines and 1 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(const_trait_impl)]`, `#[allow(non_upper_case_globals)]`, `#[allow(non_upper_case_globals)]`.
Public surface under test: `trait Clash`, `constant trait`, `constant fn`.
Rustdoc-test directives: compile-flags:=1.
Representative checks: `//@ compile-flags: -Znext-solver`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ compile-flags: -Znext-solver`
- unstable feature gate `const_trait_impl`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `compile-flags:` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
