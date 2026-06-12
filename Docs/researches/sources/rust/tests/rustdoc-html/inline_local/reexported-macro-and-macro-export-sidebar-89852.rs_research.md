# Research: sources/rust/tests/rustdoc-html/inline_local/reexported-macro-and-macro-export-sidebar-89852.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/reexported-macro-and-macro-export-sidebar-89852.rs` is a small Rust crate or auxiliary crate named by `reexported-macro-and-macro-export-sidebar-89852` with 17 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/89852.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![no_core]`, `#![feature(no_core)]`, `#[macro_export]`.
Public surface under test: `re-export crate::repro as repro2`, `macro repro`.
Rustdoc-test directives: !matchesraw=1, edition:2018=1, matchesraw=1.
Representative checks: `//@ edition:2018`; `//@ matchesraw 'foo/sidebar-items.js' '"repro"'`; `//@ !matchesraw 'foo/sidebar-items.js' '"repro".*"repro"'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ edition:2018`
- unstable feature gate `no_core`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `!matchesraw` 1, `edition:2018` 1, `matchesraw` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
