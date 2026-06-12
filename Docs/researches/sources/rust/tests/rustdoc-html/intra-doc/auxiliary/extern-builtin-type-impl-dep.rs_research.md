# Research: sources/rust/tests/rustdoc-html/intra-doc/auxiliary/extern-builtin-type-impl-dep.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/auxiliary/extern-builtin-type-impl-dep.rs` is a small Rust crate or auxiliary crate named by `extern-builtin-type-impl-dep` with 29 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: [f64::clone].

## Important APIs/Data Structures

Crate/item attributes: `#![feature(lang_items, rustc_attrs)]`, `#![crate_type = "rlib"]`, `#![no_std]`, `#[rustc_allow_incoherent_impl]`, `#[lang = "eh_personality"]`, `#[panic_handler]`.
Public surface under test: `function method`, `struct DerefsToF64`.
Implementation blocks under test: `impl core::ops::Deref for DerefsToF64`, `impl f64`.
Rustdoc-test directives: no-prefer-dynamic=1.
Representative checks: `//@ no-prefer-dynamic`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `lang_items, rustc_attrs`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `no-prefer-dynamic` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
