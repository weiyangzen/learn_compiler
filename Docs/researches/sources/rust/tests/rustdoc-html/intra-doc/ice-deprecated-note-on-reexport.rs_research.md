# Research: sources/rust/tests/rustdoc-html/intra-doc/ice-deprecated-note-on-reexport.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/ice-deprecated-note-on-reexport.rs` is a small Rust crate or auxiliary crate named by `ice-deprecated-note-on-reexport` with 12 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that the intra-doc link in `deprecated` note is resolved at the correct / location (ie in the current crate and not in the reexported item's location/crate) and / therefore doesn't crash. / This is a regression test for <https://github.com/rust-lang/rust/issues/151028>..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[deprecated(note = "use [`std::mem::forget`]")]`, `#[doc(inline)]`.
Public surface under test: `re-export std::mem::drop`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
