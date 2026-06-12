# Research: sources/rust/tests/rustdoc-html/intra-doc/auxiliary/my-core.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/auxiliary/my-core.rs` is a small Rust crate or auxiliary crate named by `my-core` with 30 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: Some char docs.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(no_core, lang_items, rustdoc_internals, rustc_attrs)]`, `#![no_core]`, `#![rustc_coherence_is_core]`, `#![crate_type="rlib"]`, `#[rustc_doc_primitive = "char"]`, `#[lang = "pointee_sized"]`, `#[lang = "meta_sized"]`, `#[lang = "sized"]`, `#[lang = "clone"]`, `#[lang = "copy"]`.
Public surface under test: `function len_utf8`, `trait PointeeSized`, `trait MetaSized`, `trait Sized`, `trait Clone`, `trait Copy`.
Implementation blocks under test: `impl char`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `no_core, lang_items, rustdoc_internals, rustc_attrs`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
