# Research: sources/rust/tests/rustdoc-html/inline_cross/ice-import-crate-57180.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/ice-import-crate-57180.rs` is a small Rust crate or auxiliary crate named by `ice-import-crate-57180` with 9 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/57180.

## Important APIs/Data Structures

Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: aux-build:issue-57180.rs=1.
Representative checks: `//@ aux-build:issue-57180.rs`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

A `main` function is present for executable/doctest scenarios, but in rustdoc-html mode the key observable is still the produced documentation or doctest harness behavior.

## Dependencies

- `//@ aux-build:issue-57180.rs`
- `extern crate issue_57180`
- `use issue_57180::Trait`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-57180.rs` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
