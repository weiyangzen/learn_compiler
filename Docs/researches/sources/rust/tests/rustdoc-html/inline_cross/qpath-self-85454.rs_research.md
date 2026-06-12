# Research: sources/rust/tests/rustdoc-html/inline_cross/qpath-self-85454.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/qpath-self-85454.rs` is a small Rust crate or auxiliary crate named by `qpath-self-85454` with 31 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/85454.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `enum ControlFlow`, `trait FromResidual`, `trait Try`, `module reexport`, `re-export issue_85454::*`.
Rustdoc-test directives: aux-build:issue-85454.rs=1, build-aux-docs=1, has=4.
Representative checks: `//@ aux-build:issue-85454.rs`; `//@ build-aux-docs`; `//@ has foo/trait.FromResidual.html`; `//@ has - '//pre[@class="rust item-decl"]' 'pub trait FromResidual<R = <Self as Try>::Residual> { // Required method fn from_residual(residual: R) -> Self; }'`; `//@ has foo/reexport/trait.FromResidual.html`; `//@ has - '//pre[@class="rust item-decl"]' 'pub trait FromResidual<R = <Self as Try>::Residual> { // Required method fn from_residual(residual: R) -> Self; }'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:issue-85454.rs`
- `extern crate issue_85454`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-85454.rs` 1, `build-aux-docs` 1, `has` 4.
Observed generated pages include: `foo/trait.FromResidual.html`, `foo/reexport/trait.FromResidual.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
