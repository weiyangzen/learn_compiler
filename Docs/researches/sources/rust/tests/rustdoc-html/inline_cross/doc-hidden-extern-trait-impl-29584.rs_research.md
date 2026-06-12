# Research: sources/rust/tests/rustdoc-html/inline_cross/doc-hidden-extern-trait-impl-29584.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/doc-hidden-extern-trait-impl-29584.rs` is a small Rust crate or auxiliary crate named by `doc-hidden-extern-trait-impl-29584` with 12 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/29584.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_29584"]`.
Public surface under test: `re-export issue_29584::Foo`.
Rustdoc-test directives: !hasraw=1, aux-build:issue-29584.rs=1, has=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:issue-29584.rs`; `//@ ignore-cross-compile`; `//@ has issue_29584/struct.Foo.html`; `//@ !hasraw - 'impl Bar for'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:issue-29584.rs`
- `//@ ignore-cross-compile`
- `extern crate issue_29584`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!hasraw` 1, `aux-build:issue-29584.rs` 1, `has` 1, `ignore-cross-compile` 1.
Observed generated pages include: `issue_29584/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
