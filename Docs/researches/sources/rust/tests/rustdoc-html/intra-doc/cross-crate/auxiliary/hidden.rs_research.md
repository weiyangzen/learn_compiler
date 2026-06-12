# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/auxiliary/hidden.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/auxiliary/hidden.rs` is a small Rust crate or auxiliary crate named by `hidden` with 20 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: Link to [`ready`](function@ready).

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "hidden_dep"]`, `#![deny(rustdoc::broken_intra_doc_links)]`, `#[doc(hidden)]`.
Public surface under test: `function ready`, `struct Ready`, `module __reexport`, `module future`, `re-export crate::*`, `re-export self::ready::{ready, Ready}`.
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
