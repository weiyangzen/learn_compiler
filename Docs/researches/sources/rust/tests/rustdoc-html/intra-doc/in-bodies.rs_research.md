# Research: sources/rust/tests/rustdoc-html/intra-doc/in-bodies.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/in-bodies.rs` is a small Rust crate or auxiliary crate named by `in-bodies` with 31 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: we need to make sure that intra-doc links on trait impls get resolved in the right scope / Let's link to [SomethingOutOfScope] while we're at it. / FIXME: intra-links resolve in their nearest module scope, not their actual scope in cases / Let's link to [SomethingOutOfScope] while we're at it..

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `struct SomethingOutOfScope`, `struct OtherStruct`, `struct SomeStruct`, `trait SomeTrait`, `module inner`, `module other`.
Implementation blocks under test: `impl SomeTrait for OtherStruct`, `impl SomeTrait for SomeStruct`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use inner::SomethingOutOfScope`
- `use SomeTrait`
- `use inner::SomethingOutOfScope`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
